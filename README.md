# SkySync Mobile

Aplicação Android do **SkySync** para passageiros e visitantes do aeroporto.

Projeto desenvolvido no âmbito da unidade curricular de **Acesso Móvel a Sistemas de Informação (AMSI)** do TeSP em Programação de Sistemas de Informação — Politécnico de Leiria (ESTG), 2026/27.

> Consome a API REST do SkySync - Ainda em desenvolvimento.

---

## Funcionalidades

### Visitante (sem conta)
- Consultar voos (partidas e chegadas)
- Ver o detalhe de um voo: horários, porta de embarque, estado e escalas

### Passageiro (com conta)
- Login
- Consultar os seus bilhetes
- Ver o estado do check-in e a bagagem associada
- Comprar bilhetes
- E todas as restantes funcionalidades do visitante

---

## Tecnologias

- **Java**
- **Android SDK**, mínimo API 26 (Android 8.0 Oreo)
- Comunicação com a API REST: Em desenvolvimento (Volley)
- Persistência local: SQLite / SharedPreferences
- Android Studio

---

## Estrutura

```
app/src/main/java/---/package/
├── activities/   # Ecrãs da aplicação
├── adapters/     # Adapters das listas
├── models/       # Voo, Bilhete, Escala...
├── network/      # Pedidos à API
└── utils/        # Funções auxiliares
```

---
