# Automotive Digital Dashboard MVP

Projeto demonstrativo de painel digital automotivo com:

- Backend local em Node.js simulando sinais veiculares CAN/OBD.
- API REST para status, sinais, frames e injeção de falhas.
- WebSocket para telemetria em tempo real.
- Frontend em React/Vite com painel digital, gauges, tell-tales e console CAN.

> Importante: este projeto é educacional e usa dados simulados. Não conecte em ECU, chicote ou OBD real sem interface automotiva adequada, isolamento elétrico, documentação técnica do veículo, proteção read-only e validação de segurança.

## Como executar

### 1. Backend

```bash
cd backend
npm install
npm run dev
```

Servidor local:

```text
http://localhost:4000
ws://localhost:4000/ws
```

### 2. Frontend

Em outro terminal:

```bash
cd frontend
npm install
npm run dev
```

Abra o endereço mostrado pelo Vite, normalmente:

```text
http://localhost:5173
```

## Endpoints principais

```text
GET  /api/health
GET  /api/signals
GET  /api/can/frames
GET  /api/obd/pids
GET  /api/faults
POST /api/faults
POST /api/mode
WS   /ws
```

## Exemplo de injeção de falha

```bash
curl -X POST http://localhost:4000/api/faults \
  -H "Content-Type: application/json" \
  -d '{"engine":true,"can":true}'
```

## Próximas evoluções

1. Adicionar adaptador SocketCAN/Linux.
2. Adicionar parser DBC.
3. Criar camada OBD-II read-only.
4. Criar replay de logs CAN.
5. Separar Safety Lane em processo independente.
6. Preparar build embarcado para Raspberry Pi/Jetson/i.MX/Renesas.
