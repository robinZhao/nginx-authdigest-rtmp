# nginx-authdigest-rtmp
docker buildx build --platform linux/amd64,linux/arm64  --build-arg ENABLED_MODULES="nginx-http-auth-digest nginx-http-flv-module"  -t nginx:1.31.2-alpine . --push
