# TP 29 : RabbitMQ (Management) avec Docker + Exchange/Queue/Binding + Publish/Consume

## Objectif

Installer RabbitMQ avec Docker, créer un exchange et une queue, effectuer un binding, publier et lire un message.

## 1. Installation et lancement de RabbitMQ



![alt text](1.png)

## 2. Accès à l'interface Web

- URL : http://localhost:15672
- Username : guest
- Password : guest

La page Overview affiche les informations du serveur RabbitMQ.


![alt text](2.png)

## 3. Création de l'Exchange

- Name : 2iteExchange
- Type : direct
- Durability : Durable

![alt text](3-1.png)

## 4. Création de la Queue

- Name : 2iteQueue
- Type : Classic
- Durability : Durable

![alt text](4.png)

## 5. Configuration du Binding

Le binding permet de relier l'exchange à la queue.

Une erreur apparaît lorsque la destination est vide.

![alt text](5.png)

Pour corriger cette erreur :

- To queue : 2iteQueue
- Routing key : vide

![alt text](6.png)

## 6. Publication du message

Dans Publish message :

- Routing key : vide
- Payload : Hi I'm Ouam from RabbitMQ WebUI

![alt text](7.png)

## 7. Vérification de la réception

La queue contient un message disponible :

- Ready : 1
- Unacked : 0
- Total : 1

![alt text](image-2.png)

## 8. Lecture du message

Dans Get messages :

- Ack Mode : Nack message requeue true
- Encoding : Auto string / base64
- Messages : 1

Le message est lu et remis dans la queue.

![alt text](9.png)


