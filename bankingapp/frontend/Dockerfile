FROM alpine/git AS source
ARG BRANCH=main
RUN git clone --depth 1 --branch ${BRANCH} https://github.com/mmenapace/SomeBankingApp.git /src

FROM node:22-alpine AS build
WORKDIR /app
COPY --from=source /src/frontend/package* ./
RUN npm ci
COPY --from=source /src/frontend/ .
ARG API_URL=/api
RUN sed -i "s#http://127.0.0.1:8000#${API_URL}#" src/app/core/auth.ts
RUN grep -n "/api" src/app/core/auth.ts
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist/SomeBankingFrontend/browser /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80 
