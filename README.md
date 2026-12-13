# yamlgen: Kubernetes YAML Validator

A small web app and API that catch structural mistakes in Kubernetes manifests **before** you run `kubectl apply`. Paste one or more YAML documents into a Monaco editor (the editor used by VS Code) and get errors for each document right away.

![Next.js](https://img.shields.io/badge/Next.js_14-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![MUI](https://img.shields.io/badge/MUI-007FFF?logo=mui&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)

**🔗 Live demo: [yamlgen.vercel.app](https://yamlgen.vercel.app)**

![yamlgen screenshot](docs/screenshot.png)

## ✨ Features

- **Multi-document support**: validates every document in a `---` separated file and reports errors by document index.
- **Required field checks**: `apiVersion`, `kind`, `metadata` and `metadata.name`.
- **Rules for each kind**:
  | Kind | Checks |
  | --- | --- |
  | `Deployment` | `spec`, `spec.template` |
  | `Service` | `spec`, `spec.ports` |
  | `Pod` | `spec`, `spec.containers` |
- **Readable YAML parse errors** for broken indentation or syntax.
- **Copy buttons** for the input YAML and the validation result.
- **REST API** (`POST /api/validate`) that you can call from CI or scripts.

## 🚀 Quick start

```bash
git clone https://github.com/pranaysamudrala/yamlgen.git
cd yamlgen
npm install
npm run dev
# open http://localhost:3000
```

## 🔌 API

Try it against the live deployment, or use `http://localhost:3000` locally:

```bash
curl -X POST https://yamlgen.vercel.app/api/validate \
  -H "Content-Type: application/json" \
  -d '{"yaml": "apiVersion: apps/v1\nkind: Deployment\nmetadata:\n  name: web\n"}'
```

```json
{
  "success": false,
  "errors": [{ "docIndex": 0, "message": "'spec' is required for Deployment" }]
}
```

| Status | Meaning |
| --- | --- |
| `200` + `success: true` | All documents are valid |
| `200` + `success: false` | Validation errors in `errors[]` |
| `400` | Body is missing a `yaml` string |
| `405` | Method other than `POST` |

## 🗂️ Project structure

```
pages/
  index.tsx          # UI: Monaco editor, results panel
  api/validate.ts    # POST /api/validate
utils/
  validator.ts       # validateKubernetesYAML(): parsing + rules
```

## 🧭 Roadmap

- [ ] Validate against the official Kubernetes OpenAPI schemas
- [ ] Add rules for `StatefulSet`, `Ingress`, `ConfigMap` and `Secret`
- [ ] Best-practice warnings (missing resource limits, `latest` image tag, missing probes)
- [ ] GitHub Action wrapper for CI

## ⚠️ Scope

This tool validates **structure only**. It does not contact a cluster or check every field against the API schema. Use `kubectl apply --dry-run=server` for a full check.
