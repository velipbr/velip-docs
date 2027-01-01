# Connect by signing in

*Connect Claude, ChatGPT, Cursor or another AI platform to the Velip MCP server with your Velip login, without copying a token.*

Your client only needs the URL of the server:

| Server | URL |
| --- | --- |
| Messaging (SMS, voice, WhatsApp, e-mail, campaigns) | `https://vox20.velip.com.br/mcpserver/velip` |
| [Velip AI Tuning](tuning.md) | `https://vox20.velip.com.br/mcpserver/tuning` |

## Steps

1. Add the URL in your client:

   | Client | Where |
   | --- | --- |
   | Claude.ai and Claude Desktop | Settings > Connectors > Add custom connector |
   | ChatGPT | Developer mode > create a connector with the URL and OAuth authentication |
   | Claude Code | `claude mcp add --transport http velip https://vox20.velip.com.br/mcpserver/velip`, then `/mcp` to sign in |
   | Cursor | In `mcp.json`, only the `url`, without `headers` |

2. The Velip login opens in the browser. Sign in with your own user.
3. Check which application is asking and where you will return to. Choose the APIs it may use and click **Authorize**.
4. Type the 6-digit code sent to your e-mail. You return to the client, already connected.

Finish within 10 minutes. After that the request expires: remove the connection in the client and add it again.

Only authorize a connection that you started yourself. If a link asked you to authorize and you did not start it, close the page.

**Who can connect to Messaging:** users allowed to create integration tokens, in an account with the APIs enabled. AI Tuning has [its own rule](tuning.md#connect).

## Other AI platforms

After the login, Velip only sends the access to known addresses: Claude, ChatGPT, Cursor, Antigravity and applications installed on your computer. To connect **another platform**, allow its return address in your account first:

1. In the platform, copy the address shown in its OAuth settings as **Redirect URL** or **Callback URL**.
2. In the Velip panel, open **Integrations > MCP Server > Other platforms** and click **Allow platform**.
3. Enter a name and paste the full address. Confirm with the code sent to your e-mail.
4. Connect from the platform with the URL of the server. If it had already tried, remove the connection there and add it again.

Rules:

- The address must start with `https://` and be identical to the one the platform uses. Wildcards are not accepted.
- It is valid only for your account, up to 10 platforms.
- Whoever controls the address can receive the access that someone in your account authorizes. Never allow an address that you received in a message.
- Removing a platform immediately turns off the connections made through it.

If the platform accepts an `Authorization` header, a [token created in the panel](authentication.md) works for Messaging and nothing needs to be allowed.

## Managing connections

Each connection appears in **Integrations > MCP Server** with the **OAuth** label. There you change the APIs it can use or revoke it, which disconnects the application.

- A connection expires after 60 days without use, or 7 days after it was created if it was never used. Connect again to renew it.
- If your account only accepts authorized IPs, cloud applications such as Claude.ai and ChatGPT work only if their outbound IP is on the list.
- Phone numbers and e-mails come masked in the results of these connections.

## For developers of MCP clients

The server follows the MCP authorization specification (OAuth 2.1). A request without a token returns `401` with a `WWW-Authenticate` header that points to the metadata, and the client finds the rest from there.

| Topic | Behavior |
| --- | --- |
| Registration | Dynamic Client Registration, without a previous agreement. Body of up to 64 KB and 10 addresses |
| `redirect_uris` | `http` on `localhost`, `127.0.0.1` or `[::1]`, on any port, is always accepted. An `https` address must be one of the known ones or have been allowed by an account |
| Several addresses | The accepted ones are registered and returned in `redirect_uris`. Use one of them |
| PKCE | Required, with `S256` |
| Authorization code | Valid for 5 minutes, single use |
| Access token | Send it as `Authorization: Bearer`. There is no refresh token: when the server answers `401`, start the sign-in again |

Errors about the return address:

| Where | Answer | What to do |
| --- | --- | --- |
| Registration | HTTP `400`, `invalid_redirect_uri` | No address of the request is accepted. Allow it in **Other platforms** and register again |
| Login page | "This application is not among the ones your account can connect" | The address was not allowed by **this** account |
| Token | HTTP `400`, `invalid_grant` | The platform was removed after the authorization, or the code expired or was already used |

## Related

- [Authentication](authentication.md): tokens created in the panel
- [Permissions](permissions.md): what each channel allows
- [Custom MCP clients](clients/custom.md)
