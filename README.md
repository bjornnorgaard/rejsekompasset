# Rejsekompasset

Statisk webapp til prisberegning af rejser — serveres af Nginx. Ingen backend eller database; logikken kører i browseren.

**Live (Mimir):** [https://rejsekompasset.bybear.dk](https://rejsekompasset.bybear.dk)

## Lokal udvikling

Åbn `index.html` i browseren, eller kør containeren:

```bash
docker build -t rejsekompasset:local .
docker run --rm -p 8080:8080 --user 101 rejsekompasset:local
```

Åbn `http://localhost:8080`. Health: `http://localhost:8080/healthz` (forvent 200).

## Deploy på Mimir

Produktion kører via [mimir](https://github.com/bjornnorgaard/mimir) (`mimir-workload` + Argo CD), ikke rå kustomize.

| | |
| --- | --- |
| Namespace | `rejsekompasset-prod` |
| Hostname | `rejsekompasset.bybear.dk` |
| Image | `ghcr.io/bjornnorgaard/rejsekompasset` |
| App manifest | `deploy/mimir/services.prod.yaml` |

CI (`.github/workflows/deploy.yaml`) bygger på `main`, pusher til GHCR, og bumper `image.tag` i `services.prod.yaml`. Argo synkroniserer derefter.

Operatoren ejer Gateway-listener, Certificate, Helm-values og Argo Application. Se mimir-runbooks: `app-developer-onboarding.md` / `app-operator-onboarding.md`.
