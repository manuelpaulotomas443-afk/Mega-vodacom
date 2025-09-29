`whatsapp-web.js`:

Crie um novo arquivo `app.js`
const { Client } = require('whatsapp-web.js');
const client = new Client();

client.on('ready', () => {
  console.log('Cliente pronto!');
});

client.on('message', (message) => {
  if (message.body === '!oi') {
    message.reply('Olá! Como posso ajudar?');
  } else if (message.body === '!ajuda') {
    message.reply('Comandos disponíveis: !oi, !ajuda');
  }
});

client.initialize();
*Configure o número de telefone*
const numeroTelefone = '+258877995322';
client.on('qr', (qr) => {
  // Gera o QR Code para autenticar o número de telefone
  console.log(`QR Code: ${qr}`);
});
*Execute o aplicativo*
node app.js
