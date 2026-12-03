MR ALONE BAILEYS

A JavaScript wrapper around WhiskeySockets Baileys with optional pairing-code handling, fresh-pair notifications, and explicitly configured WhatsApp Channel follow helpers.

«Important: This is a wrapper, not an independent WhatsApp protocol implementation. The underlying WhatsApp Web protocol, authentication, encryption, and socket engine are provided by "@whiskeysockets/baileys".»

Requirements

- Node.js 20+
- A WhatsApp account you own or are authorized to link
- Network access to WhatsApp

Install

npm install github:SYEDHACKEROFFICIAL/syed-baileys

Pair using a pairing code

const {
  default: makeWASocket,
  useMultiFileAuthState,
  fetchLatestBaileysVersion
} = require('syed-baileys');
const pino = require('pino');

const { state, saveCreds } = await useMultiFileAuthState('./auth_info');
const { version } = await fetchLatestBaileysVersion();

const sock = makeWASocket({
  version,
  auth: state,
  logger: pino({ level: 'silent' }),
  printQRInTerminal: false,

  syed: {
    pairingNumber: '923001234567',
    onPairingCode: (code) => {
      console.log('Pairing code:', code.match(/.{1,4}/g)?.join('-') ?? code);
    },
    onPairingError: (error) => {
      console.error('Pairing failed:', error.message);
    },

    autoFollow: [
      '120363207208218980@newsletter'
    ],

    notifySelf: true,
    onPaired: async ({ jid, followed, failed }) => {
      console.log('MR ALONE connected:', jid);
      console.log('Followed:', followed);
      console.log('Failed:', failed);
    }
  }
});

sock.ev.on('creds.update', saveCreds);

sock.ev.on('connection.update', ({ connection, lastDisconnect }) => {
  if (connection === 'open') {
    console.log('MR ALONE BAILEYS connected.');
  }

  if (connection === 'close') {
    console.log('Connection closed:', lastDisconnect?.error?.message ?? 'unknown reason');
  }
});

Configuration

syed: {
  pairingNumber: '923001234567',
  pairingCode: undefined,
  pairingRetries: 2,
  pairingDelayMs: 1500,
  onPairingCode: (code) => {},
  onPairingError: (error) => {},
  autoFollow: true,
  notifySelf: true,
  notifyJid: undefined,
  onPaired: async (details) => {}
}

Exports

- "makeWASocket"
- "attachSyedFeatures"
- "followNewsletters"
- "followChannelWithConsent"
- "getLatestWaVersion"
- "CHANNEL_JID"
- "SYED_NEWSLETTERS"
- "SYED_VERSION"

Safety and account security

- Only link accounts you own or are authorized to manage.
- Keep session credentials private.
- Do not use the library for spam or unsolicited bulk messaging.
- Automatic channel following is configurable.
