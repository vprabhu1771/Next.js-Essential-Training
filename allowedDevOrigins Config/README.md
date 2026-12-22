In `next.config.ts`, you need to add `allowedDevOrigins` and include your LAN IP (hostname only, without protocol or port).

### Configuration Example

```ts
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  allowedDevOrigins: ["192.168.1.211"],
};

export default nextConfig;
```

After saving, **restart the `next dev` server** for the configuration to take effect.

### Key Points

- **Write only the hostname**: Do not include `http://` or `:3000`. Next.js only matches the hostname portion of the request's `Origin` header, ignoring protocol, port, path, and query parameters.
- **Restart is required**: The configuration is read when `next dev` starts; modifications will not take effect without restarting.
- **This configuration only affects the development environment**: The production build (`next build` / `next start`) is not subject to this restriction.

If you need to allow multiple IPs or hostnames, separate them with commas:

```ts
allowedDevOrigins: ["192.168.1.211", "192.168.1.100"],
```
