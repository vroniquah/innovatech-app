# --- ETAPA 1: Compilación ---
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# --- ETAPA 2: Servidor Web Seguro ---
# Usamos nginx unprivileged para cumplir con la rúbrica de mínimo privilegio
FROM nginxinc/nginx-unprivileged:alpine
# Copiamos los archivos estáticos (ajusta 'dist' o 'build' según tu proyecto)
COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 8080
CMD ["nginx", "-g", "daemon off;"]