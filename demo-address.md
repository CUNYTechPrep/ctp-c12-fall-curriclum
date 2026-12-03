# Your Demo Address

*For teams with an app deployed on Azure Container Apps · one small PR,
one setting, one message to your instructor · gets your team
`https://<team>.c12.demos.cunytechprep.org` in time for demo day*

# tl;dr

Azure gave your app an address nobody can remember. We're giving it one
people can type. Your app keeps running exactly where it is, in your own
Azure account, and a small proxy the program runs forwards the new address
to it. On your side it's three things: tell the app its new name, tell
GitHub, and tell me.

## Mail forwarding

You moved in when you deployed, and the address on the door is something
like `storycode.happyfield-1a2b3c4d.eastus.azurecontainerapps.io`. What
we're setting up is mail forwarding: anything sent to
`storycode.c12.demos.cunytechprep.org` gets delivered to that door.

Forwarding has one catch. Your app still thinks it lives at the old
address. Every time it writes a return address, like "send this person
back here after they sign in," it writes the wrong one. So two of the
steps below are nothing more than telling the app what its public name is.

## Before you start

Your app is deployed, and `/api/health` answers at its Azure address. Pick
your team's name for the address: lowercase letters, digits, and hyphens,
nothing else.

## 1 · Let the new address submit forms (one PR)

Next checks where a form submission came from, and refuses it when the
address in the browser isn't the address the app is hosted at. Behind the
proxy those are always different. In `apps/web/next.config.ts`, add the
`experimental` block next to what's already there:

```ts
const nextConfig: NextConfig = {
  serverExternalPackages: ["@electric-sql/pglite", "pglite-prisma-adapter"],

  // Behind the class demo proxy, the address in the browser isn't the
  // address this app is hosted at. Say which outside addresses may post forms.
  experimental: {
    serverActions: { allowedOrigins: ["*.c12.demos.cunytechprep.org"] },
  },
};
```

Merge it and let your pipeline deploy. It changes nothing on localhost or
at your Azure address.

## 2 · Tell the app its public address (one setting)

Set `AUTH_URL` on your container app, next to your other `AUTH_`
variables:

```bash
az containerapp update -n <app> -g <resource-group> \
  --set-env-vars AUTH_URL=https://<team>.c12.demos.cunytechprep.org
```

You've met this variable before. It's the one from week 8 that made
sign-in work in a Codespace, and it's here for the same reason: the app
can't work out its own public address from the inside, so you tell it.
Changing a setting makes a new revision, so check that the new one is the
revision taking traffic.

## 3 · Tell GitHub

In your **production** OAuth app (GitHub → Settings → Developer settings →
OAuth Apps), change both URLs:

- Homepage URL: `https://<team>.c12.demos.cunytechprep.org`
- Authorization callback URL:
  `https://<team>.c12.demos.cunytechprep.org/api/auth/callback/github`

From here on, sign-in always comes back to the demo address, even if
someone starts from the Azure one.

## 4 · Send me two things

Post these in your team channel and tag me:

1. the name you picked
2. your app's Azure address, with no `https://` in front:

```bash
az containerapp show -n <app> -g <resource-group> \
  --query properties.configuration.ingress.fqdn -o tsv
```

I add your line to the proxy and create the DNS record and the
certificate. That takes a few minutes, and I'll reply when it's live.

## 5 · Check it

1. `curl -I https://<team>.c12.demos.cunytechprep.org/api/health` says
   `200`.
2. Sign in. The address bar stays on the demo address the whole way
   through GitHub and back, and you land signed in.
3. Submit a form: create one of whatever your app creates.
4. Do it once more on your phone.

## When it goes sideways

| What you see | What it usually means |
|---|---|
| `No demo lives at …` | The proxy doesn't have your line yet. That's step 4, and it's on me. |
| A 404 page from Azure | The Azure address you sent me doesn't match your app. Run the command in step 4 again and compare. |
| After GitHub you land on `localhost`, `0.0.0.0`, or the `azurecontainerapps.io` address | `AUTH_URL` isn't set on the revision that's serving. Check the spelling, and check which revision has traffic. |
| GitHub says `redirect_uri` is not associated with this application | The callback URL in step 3 doesn't exactly match. Check `https`, the team name, and the path. |
| A form fails, and your logs say `Invalid Server Actions request` | Step 1 isn't deployed yet. |
| The first page takes ten seconds, then it's fast | Your app scaled to zero and just woke up. That's the cold start from week 9, working as designed. |

So, what's your team's address going to be? 🔰
