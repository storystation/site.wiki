# Utilisation des WebSockets
> API WebSocket, aucun paquet à installer via NPM ou autre. [Voir la doc MDN](https://mzl.la/2Niocye).

### Création d'un objet `WebSocket`
`ws = new WebSocket('wss://www.example.com/socketserver'); // Careful, remember to use (ws:// || wss://) and not (http:// || https://)`

### Envoi d'un message vers le serveur
```
ws.onopen = (event) => {
  ws.send('Message a envoyer'); // Message to sent, use JSON.stringify() to send valid JSON data if necessary.
};
```
### Lecture d'un message du serveur
```
ws.onmessage = (event) => {
  // The data returned can be accessed by event.data
  console.log(event); // The message returned by the server, use JSON.parse() to parse it to a valid JSON format if necessary.
};
```