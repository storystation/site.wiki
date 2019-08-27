# Utilisation des WebSockets
> API WebSocket, aucun paquet à installer via NPM ou autre. [Voir la doc MDN](https://mzl.la/2Niocye).

### Création d'un objet `WebSocket`
Une fois que l'objet `WebSocket` est créé, celui-ci va ouvrir une connexion entre l'application et le serveur.

_Note : Bien penser à utiliser (`ws://` ou `wss://`) au lieu de (`http://` ou `https://`) pour les connexions `WebSockets` entre serveur et application._
```
ws = new WebSocket('wss://www.example.com/socketserver');
```

### Envoi d'un message vers le serveur
Lorsque la connexion est ouverte avec le serveur, il est possible d'envoyer des messages vers le serveur.

_Note : Si les données à envoyer sont des données JSON, penser à utiliser `JSON.strigify()` pour envoyer des données valides._
```
ws.onopen = (event) => {
  ws.send('Message a envoyer'); // Message to sent.
};
```
### Lecture d'un message du serveur
Lorsque le serveur envoi un message vers l'application, un évènement `message` est envoyé à l'objet `WebSocket` (ici appelé `ws`). Pour pouvoir gérer cet évènement, il suffit d'ajouter un écouteur d'évènement de message, ou bien, d'utiliser le gestionnaire d'évènement `onmessage` (dernière solution utilisée).

_Note : Si les données retournées sont et doivent être au format JSON, il est nécessaire de devoir les décrire, penser à utiliser `JSON.parse()` pour transformer la chaîne de caractère envoyée par le serveur en données JSON valides._
```
ws.onmessage = (event) => {
  // The data returned can be accessed by event.data
  console.log(event); // The message returned by the server.
};
```
### Fermeture de la connexion avec le serveur
Lorsque la connexion et l'échange de données n'est plus nécessaire entre le serveur et l'application, il faut fermer la connexion avec cette méthode.
```
ws.close();
```
