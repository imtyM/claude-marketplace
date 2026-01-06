---
name: convex-better-auth
description: Skill to write clean and maintainable convex code with better authentication. Use when working with the convex/ directory.
---

# Convex with Better Authentication

When working with better auth and convex, all of the better auth client and
server functions apply to the project.

The client utility should live in the codebase's lib or utils directory as
auth-client.ts which should export an authClient.
This will correspond to better-auth's `authClient`.

When it comes to the server side auth client, we need to do our work inside
of convex's server. We can initialize the auth client inside of a convex like
so:

```ts
import { createAuthComponent } from "./auth";

export const someServerActionOrMutation = mutation({
  args: {
    currentPassword: v.string(),
    newPassword: v.string(),
  },
  handler: async (ctx, args) => {
    // Many Better Auth server methods require a currently authenticated
    // user, so request headers have to be passed in so session cookies
    // can be parsed and validated. The `getAuth` method provides both the
    // auth object and headers for convenience.

    // the actions here are the ones from better-auth
    const { auth, headers } = await authComponent.getAuth(createAuth, ctx);
    await auth.api.someActionFromCoreOrPlugin({
      body: {
        ...
      },
      headers, // Need to be passed in for session validation
    });
  },
});
```

These can be queries or mutations.

Its worth searching for `authComponent.getAuth` for examples of this in the
codebase.

## Tanstack Start

To call these queries or mutations from the server of something like tanstack start,
utilize the auth-server.ts utility that should be in the lib or utils directory.
It should contain:

```ts
import { convexBetterAuthReactStart } from "@convex-dev/better-auth/react-start";

export const {
 handler,
 getToken,
 fetchAuthQuery,
 fetchAuthMutation,
 fetchAuthAction,
} = convexBetterAuthReactStart({
 convexUrl: process.env.VITE_CONVEX_URL!,
 convexSiteUrl: process.env.VITE_CONVEX_SITE_URL!,
});
```

You can then do something like `fetchAuthMutation(api.admin.listUsers, {args})` to call the
convex function that will do the server side better auth work. Basically our server
delegates to convex to do the better auth work to get what we need say for SSR.

Note that using something like `fetchAuthMutation` can only be done server side, so it will
need to be within a `createServerFn`. Most of the time we don't really need to do this since
using `useSuspenseQuery(convexQuery(api.someQuery))` will already load the query server side
with the correct auth context, and simultaneously subscribe to updates on the client side.
