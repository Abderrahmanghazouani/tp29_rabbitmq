# TP 29 : RabbitMQ (Management) avec Docker + Exchange / Queue / Binding + Publish / Consume

**Objectif :**
* lancer **RabbitMQ 3.12.9** (image *management*) dans un conteneur Docker ;
* dans l'interface web, créer un **exchange** et une **queue** ;
* les relier par un **binding** ;
* **publier** un message puis le **lire** depuis la queue.

---

## 1. Notions clés

| Élément | Rôle |
|---|---|
| **Producer** | Application qui **publie** des messages. Elle les envoie toujours à un *exchange*, jamais directement à une queue. |
| **Exchange** | « Routeur » : reçoit les messages et les distribue aux queues selon son **type** et la **routing key**. |
| **Queue** | File (FIFO) qui **stocke** les messages jusqu'à ce qu'un consumer les lise. |
| **Binding** | Lien *exchange → queue*, avec une **routing key** éventuelle. |
| **Consumer** | Application qui **lit** (consomme) les messages d'une queue. |
| **Routing key** | Étiquette du message, utilisée par l'exchange pour choisir la queue. |

```
Producer ──publish(routing key)──▶ [ 2iteExchange (direct) ] ──binding──▶ [ 2iteQueue ] ──get/consume──▶ Consumer
```

**Types d'exchange :**
* **direct** : la routing key du message doit être **égale** à celle du binding ;
* **fanout** : diffusion à **toutes** les queues liées, la clé est ignorée ;
* **topic** : correspondance par motif (`*` = un mot, `#` = zéro ou plusieurs mots) ;
* **headers** : routage selon les en-têtes du message.

**Ports :**
* **5672** : AMQP, utilisé par les applications ;
* **15672** : interface web *Management*.

---

## 2. Installation avec Docker

### Étape 1 – Choisir l'image
Sur Docker Hub, page `rabbitmq` → onglet **Tags** → tag **`3.12.9-management`**. Le suffixe `-management` inclut le plugin d'interface web.

### Étape 2 – Télécharger l'image
```bash
docker pull rabbitmq:3.12.9-management
```

### Étape 3 – Lancer le conteneur
```bash
docker run -d --hostname rabbit --name rabbit-server -p 15672:15672 -p 5672:5672 rabbitmq:3.12.9-management
```
| Paramètre | Signification |
|---|---|
| `-d` | mode détaché (en arrière-plan) |
| `--hostname rabbit` | nom d'hôte interne : le nœud s'appelle `rabbit@rabbit` |
| `--name rabbit-server` | nom du conteneur |
| `-p 15672:15672` | port de l'interface web |
| `-p 5672:5672` | port AMQP du broker |

### Étape 4 – Vérifier que le conteneur tourne
```bash
docker ps
docker start rabbit-server   # pour le relancer s'il est arrêté
```
![Docker](screenshots/01-docker-rabbit-server.png)

L'image `rabbitmq:3.12.9-management` (384 Mo) est présente et le conteneur `rabbit-server` est démarré.

---

## 3. Interface Management

### Étape 5 – Connexion
Ouvrir http://localhost:15672 et se connecter avec **guest / guest**. Le compte `guest` n'est autorisé que depuis localhost.

### Étape 6 – Page Overview
La page affiche :
* les compteurs *Connections, Channels, Exchanges, Queues, Consumers* ;
* l'état du nœud **rabbit@rabbit** (RabbitMQ 3.12.9, Erlang 25.3.2.7).

### Étape 7 – Créer l'exchange `2iteExchange`
**Exchanges** → *Add a new exchange* :
* Name : `2iteExchange`
* Type : **direct**
* Durability : **Durable**

Puis cliquer sur **Add exchange**.

### Étape 8 – Ouvrir l'exchange
La page de l'exchange affiche Type = `direct`, `durable: true`, et les sections *Bindings* et *Publish message*.

### Étape 9 – Créer la queue `2iteQueue`
**Queues and Streams** → *Add a new queue* :
* Type : **Classic**
* Name : `2iteQueue`
* Durability : **Durable**

Puis cliquer sur **Add queue**.

![Queue](screenshots/02-queue-2iteQueue.png)

La queue `2iteQueue` apparaît : type *classic*, **D** (durable), état *idle*, Ready = 0.

### Étape 10 – Binding exchange → queue
Page de `2iteExchange` → *Add binding from this exchange* :
* **To queue** : `2iteQueue`
* **Routing key** : vide

Puis cliquer sur **Bind**.

> **Erreur rencontrée :** `no queue ' 2iteQueue' in vhost '/'`.
> Un **espace** s'était glissé avant le nom de la queue. RabbitMQ cherche le nom exact, espaces compris.
> Il a suffi de ressaisir `2iteQueue` sans espace.
>
> ![Erreur](screenshots/03-erreur-binding-espace.png)

![Binding](screenshots/04-binding.png)

Le binding *This exchange ⇓ 2iteQueue* est créé, avec une routing key vide.

### Étape 11 – Publier un message
Page de `2iteExchange` → **Publish message** :
* Routing key : **vide** (la même que celle du binding)
* Payload : `i am abderrahman ghazouani`

Puis cliquer sur **Publish message**. RabbitMQ affiche « **Message published.** »

![Publish](screenshots/05-publish-message.png)

> Exchange **direct** : la routing key de la publication doit être **identique** à celle du binding.
> Si elles diffèrent, le message n'est routé vers aucune queue et il est **perdu**, même si l'interface affiche « Message published, but not routed ».

### Étapes 12 et 13 – Vérifier puis lire le message
Dans **Queues and Streams** → `2iteQueue`, la colonne **Ready** passe à 1 : le message est arrivé.

Ensuite, section **Get messages** :
* Ack Mode : **Nack message requeue true**. Le message est lu puis **remis** dans la queue.
* Encoding : **Auto string / base64**
* Messages : **1**

Puis cliquer sur **Get Message(s)**.

![Get](screenshots/06-get-message.png)

Le message est bien reçu :
* **Exchange** : `2iteExchange`
* **Routing Key** : vide
* **delivery_mode** : `2`, c'est-à-dire un message *persistant*
* **Payload** : `i am abderrahman ghazouani` (26 octets, encodé en string)

> *« getting messages from a queue is a destructive action »* : avec **Ack message**, le message est retiré définitivement de la queue.
> **Nack + requeue true** le remet dans la queue, ce qui permet de tester sans la vider.

---

## 4. Résumé pour le QCM

* **RabbitMQ** est un **message broker** qui implémente le protocole **AMQP 0-9-1**. Il est écrit en **Erlang**.
* L'image Docker **`-management`** inclut l'interface web sur le port **15672**. Le port AMQP est **5672**. Identifiants par défaut : **guest/guest**, valables uniquement depuis localhost.
* Un producer publie toujours vers un **exchange**, jamais directement dans une queue. L'**exchange par défaut** (nom vide `""`) route vers la queue dont le nom est égal à la routing key.
* **Binding** = lien exchange → queue, avec une routing key.
* Les 4 types d'exchange :
  * **direct** : clé égale à celle du binding ;
  * **fanout** : diffusion à toutes les queues liées ;
  * **topic** : correspondance par motifs `*` et `#` ;
  * **headers** : routage selon les en-têtes.
* **Durable** : l'exchange ou la queue survit à un redémarrage du broker. Un message survit aussi s'il est **persistant** (`delivery_mode = 2`).
* **Ready** = messages en attente. **Unacked** = messages livrés mais pas encore acquittés.
* **Ack** : le message est confirmé et supprimé. **Nack/Reject + requeue** : le message est remis dans la queue.
* **Virtual host** (`/` par défaut) : espace de noms isolé (exchanges, queues, permissions).
* **Connection** = connexion TCP ; **Channel** = connexion logique multiplexée dans une connexion.
* Commandes Docker : `docker pull`, `docker run -d -p`, `docker ps`, `docker start/stop rabbit-server`, `docker logs rabbit-server`.

---
Auteur : Abderrahman Ghazouani – Architecture Microservices, TP 29.
