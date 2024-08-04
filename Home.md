```mermaid
graph TD
    A[Config] -->|require| B[config.json]
    A[ServerConfig] -->|require| C[serverconfig.json]
    A[Library] -->|require| D[Library.json]
    A[Functions] -->|require| E[Functions]
    A[Prepare] -->|require| F[prepare.js]
    A[SSPConnectors] -->|require| G[SSPConnectors.js]
    A[DSPConnectors] -->|require| H[DSPConnectors.js]
    A[Log] -->|require| K[log.js]
    A[http] -->|require| L[http]
    A[https] -->|require| M[https]
    A[fs] -->|require| P[fs]
    A[crypto] -->|require| R[crypto]
    A[zlib] -->|require| S[zlib]
    A[MongoClient] -->|require| V[MongoClient]
    A[async] -->|require| W[async]
    A[Agent] -->|require| X[agentkeepalive]
    A[HttpsAgent] -->|require| Y[agentkeepalive]
    A[utils] -->|require| AB[utils]

    subgraph GlobalServices
        A[globalServices] -->|new| AF[sspMinRequirementsStatsService]
        A[globalServices] -->|new| AG[dspHourlyStatsService]
        A[globalServices] -->|new| AH[userSync]
    end

    subgraph GlobalStorage
        A[globalStorage] -->|JSON.parse| AM[cluster_config]
        A[globalStorage] -->|init| AN[adapterPoints]
    end

    subgraph HTTPServer
        A[HTTPServer] -->|createServer| AS[http.createServer]
        AS -->|on connection| AT[socket.setNoDelay]
        AS -->|on request| AU[handlerRequest]
        AS -->|listen| AV[80]
    end

    subgraph HTTPS
        A[https] -->|createServer| AW[https.createServer]
        AW -->|listen| AX[443]
    end

    subgraph Prometheus
        A[Registry] -->|require| AY[prom-client]
        A[collectDefaultMetrics] -->|require| AZ[prom-client]
        A[Counter] -->|require| BA[prom-client]
    end