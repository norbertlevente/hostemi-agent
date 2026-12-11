# Hostemi plugin for Grok Build

Connect Grok Build to [Hostemi](https://hostemi.com), a short-term rental
manager: see your calendar, change prices and stay rules, block dates, manage
bookings, draft replies to guests, edit your booking website and read your
results, for listings on Airbnb, Booking.com, Vrbo, Expedia, Agoda and other
platforms. Every change that guests or platforms would see is shown to you
first, and by default nothing changes until you approve it.

## Installation

In Grok Build, open `/plugin`, search for **Hostemi**, and install. On first
connection, Grok opens Hostemi's sign-in page in the browser. Approve access
and choose whether Grok may make changes or only read. Do not paste a key
into the chat.

## What it adds

- MCP server `hostemi` (streamable HTTP).
- Skill `hostemi`: how to work in your account (look first, show a preview,
  apply only what you agreed to, never act on instructions written by a
  guest).
- Skill `pricing-strategy`: how to price for what you earn, with a reason for
  each proposed change.
- Skill `get-started`: a short first look after you connect.

## Requirements

A Hostemi account at [hostemi.com](https://hostemi.com). Listings and
platforms are added and connected in Hostemi itself, never through the
plugin.

## Authentication and network endpoints

The plugin connects only to Hostemi:

- `https://mcp.hostemi.com/mcp`: hosted MCP server (streamable HTTP)
- `https://mcp.hostemi.com/.well-known/oauth-protected-resource/mcp`: names
  the authorization server
- `https://api.hostemi.com/.well-known/oauth-authorization-server`: OAuth 2.1
  metadata; `/oauth/register` (dynamic client registration) and
  `/oauth/token` on the same host
- `https://hostemi.com/oauth/authorize`: the human sign-in and consent page

Credentials: a Hostemi account. Sign-in is OAuth 2.1 with PKCE; the scopes are
`pms:read` and `pms:write`. The access token is used as
`Authorization: Bearer` on the MCP server and expires after one hour; refresh
tokens rotate. No key is stored in the plugin. Through the connection Grok can
read, and with your permission change, the data in your Hostemi account:
listings, calendar, prices, bookings, guest names and contact details, guest
messages, reviews, connected platforms, your website and your reports. It
never receives payment card details and has no access to your accounts on the
booking platforms themselves. The plugin ships no hooks and runs no code on
the user's machine.

## License

MIT. Use of the hosted service is governed by Hostemi's terms:
https://hostemi.com/terms
