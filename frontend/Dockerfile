FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build
RUN mkdir -p /out && \
    if [ -d /app/dist/frontend/browser ]; then cp -r /app/dist/frontend/browser/. /out/; \
    else cp -r /app/dist/frontend/. /out/; fi

FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /out/ /usr/share/nginx/html/
EXPOSE 80
