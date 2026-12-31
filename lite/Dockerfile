# Only for its node binary, see below.
FROM node:22.24.0-bookworm-slim AS node

FROM dittofeed/dittofeed-lite:v0.23.0

# The image ships Node 20.19.5. Node 20 is end-of-life and has a memory corruption in its Brotli
# decoder (CVE-2026-111497), and Dittofeed decompresses answers from the URLs its webhook
# messages call. Node 22 is the newest major that this version's Temporal SDK (1.11) was
# released for; upstream's 0.24 alphas move to Node 24 together with a newer SDK. The binary is
# the official nodejs.org build, which runs on this image's older Debian too.
COPY --from=node /usr/local/bin/node /usr/local/bin/node
RUN ! ldd /usr/local/bin/node | grep "not found" \
	&& node -e 'const [a, b, c] = process.versions.node.split(".").map(Number); \
		if (a !== 22 || b * 1e3 + c < 23004) throw new Error("Node " + process.version + " is not a fixed 22.x")'
ENV NODE_VERSION=22.24.0

# Dittofeed 0.23.0 ships Next.js 13.5.6, which has no fixed release for CVE-2026-44578. Drop this
# once the upstream image has Next.js 15.5.16 or later.
COPY patch-next-upgrade.cjs /tmp/
RUN node /tmp/patch-next-upgrade.cjs /service && rm /tmp/patch-next-upgrade.cjs

COPY --chmod=0755 railway-entrypoint.sh /railway-entrypoint.sh

ENTRYPOINT ["/railway-entrypoint.sh"]
