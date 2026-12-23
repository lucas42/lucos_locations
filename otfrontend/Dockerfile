# Builder stage
# This is used to modify the frontend to add support for antimeridian journeys
# If https://github.com/owntracks/frontend/pull/164 is merged, this can be removed
FROM node:26.15.1-alpine AS builder

WORKDIR /app

# Clone the specific version of owntracks/frontend
RUN apk add --no-cache git
RUN git clone --depth 1 --branch v2.15.3 https://github.com/owntracks/frontend.git .

# Install dependencies including the antimeridian fix
# Our package-lock.json is upstream's plus the fix; regenerate it on any upstream version bump.
RUN npm pkg set dependencies.vue-leaflet-antimeridian=1.0.1
COPY package-lock.json ./
RUN npm ci

# Patch src/views/Map.vue to use the antimeridian-fixed LPolyline
# We use a range-based sed to only remove LPolyline from the vue2-leaflet import block
RUN sed -i '/import {/,/} from "vue2-leaflet";/ { /LPolyline,/d }' src/views/Map.vue && \
    sed -i '/import L from "leaflet";/a import { LPolyline } from "vue-leaflet-antimeridian";' src/views/Map.vue

# Patch session-expiry handling: oauth2-proxy (fronting this service, see
# #99) returns 401/403 - not a redirect - on API/WS calls once a session has
# expired, but upstream frontend v2.15.3 doesn't check response status
# before parsing JSON, and retries the WebSocket forever regardless. Adds a
# "session expired, sign in again" banner instead.
# See #101 - re-verify this patch on any future v2.15.3 version bump.
COPY session-expiry/api.js src/api.js
COPY session-expiry/authState.js src/authState.js
COPY session-expiry/SessionExpiredBanner.vue src/components/SessionExpiredBanner.vue
COPY session-expiry/patch.cjs patch.cjs
RUN node patch.cjs && rm patch.cjs

# Build the application
RUN npm run build

# Final stage
FROM owntracks/frontend:2.15.3
ARG VERSION
ENV VERSION=$VERSION
# Without this, info_server.py's diagnostic print()s are block-buffered and never reach docker logs
ENV PYTHONUNBUFFERED=1

# Copy the built assets from the builder stage
COPY --from=builder /app/dist /usr/share/nginx/html

RUN apk add --no-cache apache2-utils python3 openssl # Needed for htpasswd and info_server
COPY config.js /usr/share/nginx/html/config/
COPY info_server.py /app/
COPY nginx.tmpl /etc/nginx/nginx.tmpl

COPY startup.sh .
CMD ["./startup.sh"]