# configure re  

1. run dev mode keycloak container

```sh
  docker run -p 8080:8080 \
  -e KEYCLOAK_ADMIN=admin \
  -e KEYCLOAK_ADMIN_PASSWORD=admin \
  quay.io/keycloak/keycloak:latest \
  start-dev
  ```

2. open localhost:8080

3. manage realm 

4. create realm

5. client

6. create client

docker run --rm \
  --volumes-from busy_driscoll \
  quay.io/keycloak/keycloak:latest \
  export --dir /opt/keycloak/data/export --realm rpp --users realm_file
