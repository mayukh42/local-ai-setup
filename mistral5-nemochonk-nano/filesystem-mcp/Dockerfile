FROM node:24-alpine
RUN npm install -g @modelcontextprotocol/server-filesystem mcp-proxy && npm cache clean --force
USER node
EXPOSE 8015
CMD ["mcp-proxy", "--host", "0.0.0.0", "--port", "8015", "--server", "stream", "--", "mcp-server-filesystem", "/projects"]
