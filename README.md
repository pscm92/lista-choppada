# Lista da Choppada 🍺

App simples para organizar quem vai na choppada: convidados, agregados, quem bebe álcool e restrições alimentares, com um painel de indicadores (total de pessoas, litros de chopp, restrições por tipo, presença).

A lista é compartilhada em tempo real via Firebase Firestore e publicada no GitHub Pages por um GitHub Action.

## Como está organizado

| Arquivo | Para que serve |
|---|---|
| `index.html` | O app inteiro (HTML, CSS e JavaScript, sem build) |
| `firebase-config.example.js` | Modelo da configuração do Firebase |
| `firestore.rules` | Regras de acesso do banco (colar no console do Firebase) |
| `.github/workflows/pages.yml` | Publica o site e gera `firebase-config.js` a partir de um secret |

A configuração do Firebase **não fica no repositório**: o Action gera `firebase-config.js` na hora de publicar, usando o secret `FIREBASE_CONFIG`.

## Configuração

1. **Firebase**: crie um projeto, um banco *Firestore Database* e um app **Web**. Cole o conteúdo de `firestore.rules` na aba *Regras* do Firestore e publique.
2. **Secret**: em *Settings > Secrets and variables > Actions > New repository secret*, crie `FIREBASE_CONFIG` com a configuração em JSON:
   ```json
   {"apiKey":"...","authDomain":"...","projectId":"...","storageBucket":"...","messagingSenderId":"...","appId":"..."}
   ```
3. **Pages**: em *Settings > Pages*, escolha a origem **GitHub Actions**.

Cada push na `main` publica o site em `https://<usuario>.github.io/<repo>/`.

### Rodar no computador

Copie `firebase-config.example.js` para `firebase-config.js`, preencha e abra `index.html` com um servidor local (ex.: `python3 -m http.server`). Sem configuração, o app abre em *modo de teste* e não salva nada.

## Segurança

Num site estático, a configuração do Firebase (inclusive a `apiKey`) sempre chega ao navegador de quem abre a página: ela identifica o projeto, não é uma senha. A proteção vem de três camadas:

- **Regras do Firestore** (`firestore.rules`): só as coleções do app podem ser lidas ou gravadas, só com os campos, tipos e tamanhos esperados; restrição alimentar só aceita as opções da lista; um agregado precisa apontar para um convidado que existe; todo o resto é bloqueado.
- **Restrição da chave** no Google Cloud (*APIs e serviços > Credenciais*, chave "Browser key"): aceitar só requisições de `https://pscm92.github.io/*` e só a API *Cloud Firestore API*.
- **Link restrito**: não há login, então quem tem o link pode ver e editar. Compartilhe só com os convidados.

Para uma proteção maior (impedir scripts fora do site), o próximo passo seria ativar o **Firebase App Check** com reCAPTCHA.
