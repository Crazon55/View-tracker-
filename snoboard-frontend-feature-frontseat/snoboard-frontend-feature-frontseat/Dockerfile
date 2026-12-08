# Build stage
FROM node:20-alpine AS build

WORKDIR /app

ARG VITE_BASE_API_URL
ENV VITE_BASE_API_URL='https://snoboard-backend-32085867405.asia-south1.run.app'
# Seeding uses same-origin /api/seeding (vite proxy / gateway) — do not hardcode a
# different Cloud Run host here (that API has no seeding routes and returns errors).
ENV VITE_SEEDING_MOCK='false'
# Pass both with --build-arg, or keep them in the server's .env
ARG VITE_SUPABASE_URL
ARG VITE_SUPABASE_ANON_KEY

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci

# Copy source code
COPY . .

# Build the application
RUN npm run build

# Production stage
FROM nginx:alpine

# Copy built files from build stage
COPY --from=build /app/dist /usr/share/nginx/html

# Copy nginx configuration for SPA routing
RUN echo 'server { \
    listen 8080; \
    server_name _; \
    root /usr/share/nginx/html; \
    index index.html; \
    location / { \
        try_files $uri $uri/ /index.html; \
    } \
    # Cache static assets \
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ { \
        expires 1y; \
        add_header Cache-Control "public, immutable"; \
    } \
}' > /etc/nginx/conf.d/default.conf

# Expose port 8080 (Cloud Run requirement)
EXPOSE 8080

# Start nginx
CMD ["nginx", "-g", "daemon off;"]