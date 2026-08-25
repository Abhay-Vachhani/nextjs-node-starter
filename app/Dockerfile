FROM node:24-alpine

WORKDIR /app

USER node

COPY --chown=node:node entrypoint.sh /app/entrypoint.sh

ENTRYPOINT [ "sh", "/app/entrypoint.sh" ]

CMD ["tail", "-f", "/dev/null"]
# CMD ["npm", "run", "dev"]
