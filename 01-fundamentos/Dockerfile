#  1. Etapa de build
FROM node:lts-alpine AS build

WORKDIR /app

# Copiamos solo los archivos necesarios para instalar deps
COPY package*.json ./

RUN npm ci

# Copiamos el resto del código
COPY . .

# Construimos la app
RUN npm run build


# 2. Etapa de producción
FROM node:lts-alpine AS production

# Instalamos solo lo necesario para servir estáticos
RUN npm install -g http-server

WORKDIR /app

# Copiamos SOLO el resultado del build
COPY --from=build /app/dist ./dist

EXPOSE 8080

CMD ["http-server", "dist"]
