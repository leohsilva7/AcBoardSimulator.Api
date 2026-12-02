# 🔌 AcBoardSimulator.Api — Simulador de Placa IoT HVAC

Simulador de placas eletrônicas ESP32 para o ecossistema **Venther**. Lê os `Guid` das placas cadastradas no banco `VentherDb` e publica telemetria contínua via **MQTT (HiveMQ Cloud)** no tópico `telemetria/venther/{boardId}` a cada 3 segundos.

> ⚠️ **Uso exclusivo em Desenvolvimento/Homologação.** Não deve ser publicado em produção.

---

## 1. Como Iniciar

```powershell
dotnet run --project AcBoardSimulator.Api --launch-profile http
```

- **Porta padrão:** `http://localhost:5185`
- **Swagger UI:** `http://localhost:5185/swagger`

---

## 2. Como Simular Falhas para Testar Alertas

Com a `Venther.Api` e o simulador rodando, dispare presets de falha via HTTP para validar alertas ao vivo no `venther_web` e no `Venther.App`:

```bash
# Simular Vazamento Crítico de Gás (GAS_LEAK -> LOW_GAS_PRESSURE)
curl -X POST http://localhost:5185/api/simulator/{BOARD_ID}/preset/GAS_LEAK

# Simular Filtro de Ar Sujo (DIRTY_FILTER -> AIR_RESTRICTION_EVAPORATOR)
curl -X POST http://localhost:5185/api/simulator/{BOARD_ID}/preset/DIRTY_FILTER

# Simular Alta Pressão (HIGH_PRESSURE -> HIGH_PRESSURE_CUTOUT)
curl -X POST http://localhost:5185/api/simulator/{BOARD_ID}/preset/HIGH_PRESSURE

# Retornar à operação normal
curl -X POST http://localhost:5185/api/simulator/{BOARD_ID}/preset/NORMAL
```

### Presets Disponíveis
`NORMAL`, `GAS_LEAK`, `HIGH_PRESSURE`, `DIRTY_FILTER`, `DIRTY_CONDENSER`, `FREEZING`, `COMPRESSOR_FAIL`, `UNDER_VOLTAGE`, `NO_VOLTAGE`, `OUTDOOR_EXTREME`.
