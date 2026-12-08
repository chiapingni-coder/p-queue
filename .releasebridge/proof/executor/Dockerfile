# Review-only build recipe. Building/pulling this image is not authorized here.
# Native admission must bind the base digest, resulting image digest, source
# manifest, lockfile and independently verified build provenance. No tag default.
ARG NODE_BASE
FROM ${NODE_BASE}
WORKDIR /opt/proof/executor
COPY executor/package.json executor/package-lock.json executor/dependencies.mjs ./
RUN export NODE_DISABLE_COMPILE_CACHE=1 && node dependencies.mjs && npm ci --omit=dev --ignore-scripts --no-audit --no-fund --logs-max=0 --update-notifier=false && npm cache clean --force --logs-max=0 --update-notifier=false
COPY pqueue257-source-contract.mjs /opt/proof/pqueue257-source-contract.mjs
COPY executor/identity.mjs executor/probe.mjs executor/probe-cases.mjs ./
USER 65532:65532
ENTRYPOINT ["/usr/local/bin/node", "--no-warnings", "/opt/proof/executor/probe.mjs"]
