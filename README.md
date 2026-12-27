# TP 23 — Migration de Eureka vers Consul

**Auteur :** Hibatalah Hamrani — EMSI Marrakech, DDSI
**Cours :** Architecture Microservices : Conception, Déploiement et Orchestration

Projet de départ : [lachgar/ms_rest_template](https://github.com/lachgar/ms_rest_template) (Client, Car, Gateway, Server_Eureka).
Ce dépôt montre la migration de la découverte de services de **Netflix Eureka** vers **HashiCorp Consul**.

- Commit 1 : état initial (Eureka)
- Commit 2 : migration vers Consul + Docker Compose
- Commit 3 : tests, captures et corrections Docker

## Architecture

```
                 ┌──────────────┐
                 │  Consul :8500│  ← registre + health checks
                 └──────┬───────┘
         s'enregistrent │ découvrent
   ┌────────────┬───────┴─────┬──────────────┐
   │            │             │              │
SERVICE-CLIENT  SERVICE-CAR   SERVICE-GATEWAY
   :8081         :8082  ──────►  :8888  ──► lb://SERVICE-CLIENT
   └──── MySQL ──┘
```

`SERVICE-CAR` appelle `SERVICE-CLIENT` via la Gateway : `http://<gateway>:8888/SERVICE-CLIENT/api/client`.
La Gateway trouve l'adresse de `SERVICE-CLIENT` dans Consul.

## Ce qui a changé

| Élément | Avant (Eureka) | Après (Consul) |
|---|---|---|
| Dépendance | `spring-cloud-starter-netflix-eureka-client` | `spring-cloud-starter-consul-discovery` |
| Health check | — | `spring-boot-starter-actuator` (`/actuator/health`) ajouté à Car et Gateway |
| Config | bloc `eureka:` | `spring.cloud.consul.host/port/discovery` |
| Classe principale | — | `@EnableDiscoveryClient` (Client, Car, Gateway) |
| Serveur de registre | projet `server_eureka` (port 8761) | supprimé, remplacé par l'agent Consul |
| URL de la Gateway dans Car | codée en dur | propriété `gateway.url` (variable `GATEWAY_URL`) |

Exemple de configuration (Client) :

```yaml
spring:
  application:
    name: SERVICE-CLIENT
  cloud:
    consul:
      host: ${CONSUL_HOST:localhost}
      port: ${CONSUL_PORT:8500}
      discovery:
        service-name: ${spring.application.name}
        health-check-path: /actuator/health
        health-check-interval: 10s
        prefer-ip-address: ${CONSUL_PREFER_IP:false}
```

> Dans l'énoncé, `discovery: SERVICE-CLIENT` est écrit comme une simple valeur. Or `discovery` attend un objet ; le nom du service se met dans `discovery.service-name`.

## Lancer en local (sans Docker)

1. Démarrer MySQL sur le port 3306 (utilisateur `root`, sans mot de passe).
2. Démarrer Consul en mode développement :
   ```bash
   consul agent -dev        # Windows : consul.exe agent -dev
   ```
3. Démarrer les services, chacun dans son terminal :
   ```bash
   cd client  && mvn spring-boot:run
   cd car     && mvn spring-boot:run
   cd gateway && mvn spring-boot:run
   ```
4. Ouvrir http://localhost:8500 → **Services**.

### Variante utilisée pour les captures : Consul et MySQL dans Docker, services en local

```powershell
docker compose up -d --wait consul mysql
$env:DB_PORT = "3307"
# dans chaque service, après "mvn clean package" (8091 pour Client, 8082 pour Car, 8888 pour Gateway) :
java -jar target\client-0.0.1-SNAPSHOT.jar --server.port=8091 --spring.cloud.consul.discovery.hostname=localhost --spring.cloud.consul.discovery.health-check-url=http://host.docker.internal:8091/actuator/health
```

Les services se joignent par `localhost`, mais Consul, qui est dans un conteneur, doit passer par `host.docker.internal` pour vérifier leur santé. Client est sur 8091 car le port 8081 était déjà utilisé sur la machine.

## Lancer avec Docker Compose

```bash
docker compose up --build
```

Cela démarre Consul, MySQL (port 3307 sur la machine), Client, Car et Gateway.
Si le port 8081 est pris : définir `CLIENT_PORT` (par exemple `8091`) avant la commande.

## Tests

| URL | Résultat attendu |
|---|---|
| http://localhost:8500/ui/dc1/services | `SERVICE-CLIENT`, `SERVICE-CAR`, `SERVICE-GATEWAY` en vert (passing) |
| http://localhost:8081/api/client | liste des clients (appel direct) |
| http://localhost:8888/SERVICE-CLIENT/api/client | même liste, via la Gateway + Consul |
| http://localhost:8082/api/car | voitures avec leur client (Car → Gateway → Client) |

Dans Consul, cliquer sur un service pour voir le nombre d'instances, l'état de santé et l'adresse/port.

La base Car est vide au départ. Ajouter une voiture (endpoint Spring Data REST) :

```bash
curl -X POST http://localhost:8082/cars -H "Content-Type: application/json" -d '{"brand":"Dacia","model":"Logan","matricule":"12345-A-26","client_id":1}'
```

## Captures

**1. Les trois services sont enregistrés dans Consul, tous en vert**

![Services Consul](screenshots/1-consul-services.png)

**2. Détail de SERVICE-CLIENT : une instance, health checks passing**

![SERVICE-CLIENT](screenshots/2-service-client.png)

**3. Gateway → Client, adresse trouvée dans Consul** (`http://localhost:8888/SERVICE-CLIENT/api/client`)

![Gateway vers Client](screenshots/3-gateway-client.png)

**4. Car → Gateway → Client : chaque voiture avec son client** (`http://localhost:8082/api/car`)

![Car vers Client](screenshots/4-car-client.png)

## Eureka vs Consul en bref

- **Eureka** (Netflix) : uniquement la découverte de services, c'est un projet Spring Boot à part entière.
- **Consul** (HashiCorp) : découverte + health checks + stockage clé/valeur + multi-datacenter. C'est un binaire indépendant, qui marche avec n'importe quel langage.
