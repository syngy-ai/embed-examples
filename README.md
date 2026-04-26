# Botworks Embed Examples

This repository contains minimal examples for embedding a Botworks `web-application` station into a SaaS product or a custom web application.

## Production Endpoints

- Loader script: `https://embed.autostaff.cn/sdk/digi-employee.js`
- IFrame app: `https://embed.autostaff.cn/embed/stations/:stationId`
- Host API: `https://api.autostaff.cn`

## Integration Contract

The host application is responsible for:

1. Rendering a mount container for the Botworks panel.
2. Calling its own backend to fetch a short-lived `embedAccessToken`.
3. Passing browser-side UI tools through `extendsUiTools`.

The host backend is responsible for:

1. Verifying the current SaaS user and business object.
2. Signing a short-lived `embedAccessToken` for a specific `stationId`.
3. Returning JSON in the shape:

```json
{
  "token": "eat_xxx"
}
```

## Examples

- [plain-html](./examples/plain-html): static HTML integration with a textarea-based mock document.
- [react](./examples/react): React + Vite example that loads the public loader script at runtime.
- [vue](./examples/vue): Vue + Vite example that loads the public loader script at runtime.

## Expected Environment Variables

The React and Vue examples read:

- `VITE_STATION_ID`
- `VITE_EXTERNAL_CONVERSATION_ID`
- `VITE_EMBED_TOKEN_URL`

`VITE_EMBED_TOKEN_URL` should point to your own backend endpoint that returns:

```json
{
  "token": "eat_xxx"
}
```

## Host Backend Pseudocode

```ts
app.post('/api/botworks/embed-token', async (req, res) => {
  const user = await requireAuthenticatedUser(req)
  const stationId = process.env.BOTWORKS_STATION_ID
  const externalConversationId = req.body.externalConversationId

  const token = await signBotworksEmbedAccessToken({
    stationId,
    externalConversationId,
    subject: `user:${user.id}`,
    exp: Math.floor(Date.now() / 1000) + 300,
  })

  res.json({ token })
})
```

## Notes

- These examples intentionally use the public loader script URL so the repository stays independent from Botworks internal source layout.
- `extendsUiTools` are browser-session scoped and only available to the current embedded session.
- Layout support is expected to include `inline`, `sidebar`, `overlay`, and `fullscreen`.
