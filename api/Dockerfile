# Utilise une version précise et plus légère de Node.js
FROM node:22-bookworm-slim

WORKDIR /app

# Copie les fichiers de dépendances en premier pour éviter de les réinstaller à chaque fois qu'on modifie
COPY package.json package-lock.json ./

# Installe uniquement les dépendances nécessaires en production
RUN npm ci --omit=dev

# Copie le code source avec les droits de l'utilisateur node
COPY --chown=node:node src/ ./src/

# Définit la version de l'application
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}
ENV NODE_ENV=production

# Ne pas exécuter l'application en tant qu'administrateur
USER node

# Port utilisé par l'API
EXPOSE 3000

# Démarre directement le serveur
CMD ["node", "src/server.js"]