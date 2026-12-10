# Final Exam – Caderno de Consulta (CSD217)

Prova: **qui 17/12, 13:30, 110 min**, num computador do lab, open book. Vale **48 pts em ~40 questões de MC/TF** e **32 pts em 2 questões de código**.

Ordem do dia da prova:
1. Primeira passada nas 40 questões (~20 min), marcando as dúvidas.
2. Os 2 códigos (~60 min).
3. Revisão das dúvidas nos slides (~20–25 min).

> Rascunho para passar para o caderno de papel, e ele vai mudando com os simulados. As seções 1 e 2 são o kit do código, em blocos pequenos com o que fazem, como e onde usar. A seção 3 tem as pegadinhas das questões. A seção 4 é o índice.

## Mudanças (anote o que acrescentou depois de cada simulado)
- 10/12: primeira versão.

---

## 1. Código – Questão 1: Zod + Express

Pede: **criar e usar um schema Zod para validar o body** e **um endpoint que devolve o status e o JSON certos**.
Monte na ordem dos blocos abaixo, de cima para baixo no mesmo arquivo (normalmente `index.js` ou `server.js`).

### 1.1 Imports
```js
import express from 'express';
import { z } from 'zod';
```
- **O que faz:** traz o Express (o servidor) e o `z` (o construtor de schemas do Zod).
- **Onde:** nas primeiras linhas do arquivo. Se o projeto inicial já tiver, não repita.

### 1.2 Criar o app e ler JSON
```js
const app = express();
app.use(express.json());
```
- **O que faz:** cria o servidor e liga o middleware que transforma o body JSON em objeto, em `req.body`.
- **Onde:** logo depois dos imports, **antes** das rotas.
- ⚠️ Sem o `express.json()`, o `req.body` fica `undefined` e toda validação falha.

### 1.3 Schema
```js
const noteSchema = z.strictObject({
  title: z.string().min(1),
  priority: z.enum(['low', 'high']),
  dueDays: z.int().min(0).optional(),
});
```
- **O que faz:** descreve como o body **tem** que ser. Cada chave é um campo e cada regra é uma condição.
- **Como:** traduza o enunciado campo por campo, usando a tabela 1.8. Tudo é obrigatório, a não ser que tenha `.optional()`.
- **Onde:** fora das rotas, no topo, para poder reusar.
- `strictObject` rejeita campos a mais (400). Use `z.object` se o enunciado disser para ignorar campos extras.

### 1.4 "Banco" em memória
```js
const notes = [];
let nextId = 1;
```
- **O que faz:** guarda os dados num array, já que a prova não usa banco de verdade.
- **Onde:** fora das rotas. Se o projeto inicial já tiver um array ou objeto, use o dele.

### 1.5 Rota que valida o body (POST ou PUT)
```js
app.post('/notes', (req, res) => {
  const result = noteSchema.safeParse(req.body);
  if (!result.success) {
    return res.status(400).json({ error: result.error.issues });
  }
  const note = { id: nextId++, ...result.data };
  notes.push(note);
  res.status(201).json(note);
});
```
- **O que faz:** valida o body, responde **400** com a lista de erros se for inválido, e senão cria e responde **201** com o objeto.
- **Como:**
  - O `safeParse` não lança erro. Ele devolve `{ success, data }` ou `{ success, error }`.
  - O `return` **para** a função. Sem ele, o código continua e manda uma segunda resposta.
  - Use `result.data`, que é o body validado, e não `req.body`.
  - `...result.data` copia os campos validados para dentro do objeto novo.
- **Para PUT:** `app.put('/notes/:id', ...)`. Ache o item (1.6) e, se ele existir, atualize com `Object.assign(note, result.data)` e responda `res.json(note)` (200).

### 1.6 Achar por id (e responder 404)
```js
const note = notes.find(n => n.id === Number(req.params.id));
if (!note) return res.status(404).json({ error: 'Not found' });
```
- **O que faz:** pega o `:id` da URL e procura no array. Se não achar, responde 404.
- **Como:** o `req.params.id` é **string**, por isso o `Number(...)`. A rota precisa ter `:id` no caminho.
- **Onde:** no começo de GET, PUT ou DELETE de um item específico.

### 1.7 GET, DELETE e listen
```js
app.get('/notes/:id', (req, res) => {
  // bloco 1.6
  res.json(note);                      // 200 é o padrão
});

app.delete('/notes/:id', (req, res) => {
  const index = notes.findIndex(n => n.id === Number(req.params.id));
  if (index === -1) return res.status(404).json({ error: 'Not found' });
  notes.splice(index, 1);              // remove 1 item nessa posição
  res.status(204).send();              // 204 = sem corpo
});

app.listen(3000, () => console.log('http://localhost:3000'));
```
- **Onde:** o `listen` vai sempre no **fim** do arquivo. Se o projeto inicial já tiver, não repita.
- **Testar no terminal:**
  `curl -X POST localhost:3000/notes -H "Content-Type: application/json" -d '{"title":"A","priority":"high"}'`

### 1.8 Zod 4: tabela de regras

| Quero | Escrevo |
|---|---|
| objeto que rejeita chave extra | `z.strictObject({...})` |
| objeto que **remove** chave extra | `z.object({...})` |
| texto não vazio / tamanho | `z.string().min(1)` / `.max(50)` |
| email | `z.email()` |
| inteiro entre 18 e 120 | `z.int().min(18).max(120)` |
| número qualquer / positivo | `z.number()` / `z.number().positive()` |
| um de vários valores | `z.enum(['a', 'b'])` |
| booleano | `z.boolean()` |
| lista | `z.array(z.string()).min(1)` |
| campo opcional | `.optional()` (o padrão é **obrigatório**) |
| objeto aninhado | `address: z.strictObject({ city: z.string() })` |
| número vindo da URL (string) | `z.coerce.number()` |
| validar sem lançar erro | `schema.safeParse(x)` |
| validar lançando erro | `schema.parse(x)` |

### 1.9 Qual status devolver

| Situação | Status |
|---|---|
| GET/PUT/PATCH ok com corpo | `200` (`res.json(x)`) |
| POST criou | `201` |
| DELETE ok, sem corpo | `204` (`res.status(204).send()`) |
| body inválido (Zod falhou) | `400` |
| não está logado / token inválido | `401` |
| logado, mas sem permissão | `403` |
| id não existe | `404` |
| erro do servidor | `500` (nunca para input ruim) |

### 1.10 Checklist antes de entregar
- `express.json()`?
- `return` antes do `res.status(400)` e do `res.status(404)`?
- Usei `result.data` e não `req.body`?
- Converti com `Number(req.params.id)`?
- Mandei status **e** JSON?

---

## 2. Código – Questão 2: componente Lit com 1 propriedade e um CustomEvent

Pede: **um componente reativo com uma propriedade** que **dispara um CustomEvent numa condição específica**.
Normalmente fica num arquivo `.js` próprio (ex.: `temp-gauge.js`), e a página HTML o importa.

### 2.1 Import
```js
import { LitElement, html } from 'lit';
```
- **O que faz:** traz a classe base dos componentes e a tag `html` dos templates.
- **Onde:** na primeira linha do arquivo do componente.

### 2.2 Classe e propriedade reativa
```js
class TempGauge extends LitElement {
  static properties = { temp: { type: Number } };
```
- **O que faz:** cria o componente e declara a propriedade `temp`. Por estar em `static properties`, mudar `this.temp` re-renderiza sozinho.
- **Como:** o `type` (`Number`, `String`, `Boolean`) converte o atributo do HTML, que sempre chega como texto.
- ⚠️ Uma propriedade que não está aqui não é reativa.

### 2.3 Valor inicial
```js
  constructor() {
    super();
    this.temp = 20;
  }
```
- **O que faz:** define o valor padrão da propriedade.
- **Como:** o `super()` vem **sempre** primeiro. Sem ele, usar `this` dá erro.

### 2.4 Método que muda o estado e dispara o evento
```js
  increase() {
    this.temp++;
    if (this.temp > 30) {
      this.dispatchEvent(new CustomEvent('too-hot', {
        detail: { temp: this.temp },
        bubbles: true,
        composed: true,
      }));
    }
  }
```
- **O que faz:** muda a propriedade e, **se** a condição do enunciado for verdadeira, avisa quem estiver ouvindo.
- **Como:**
  - O `if` é a "condição específica" do enunciado.
  - O `'too-hot'` é o nome do evento, e é esse nome que o listener vai usar.
  - Os dados vão em `detail`. A chave se chama exatamente **detail**.
  - O `bubbles` faz o evento subir pelo DOM, e o `composed` faz ele sair do shadow DOM. Coloque os dois, por garantia.
  - O `this.dispatchEvent` dispara o evento a partir do próprio componente.

### 2.5 Template (render)
```js
  render() {
    return html`
      <p>Temperature: ${this.temp}</p>
      <button @click=${this.increase}>+1</button>
    `;
  }
}
```
- **O que faz:** descreve a tela para o valor atual. O Lit chama `render()` sozinho a cada mudança.
- **Como:**
  - `${this.temp}` mostra o valor.
  - `@click=${this.increase}` passa a função **sem `()`**. Com `()`, ela roda na hora do render.
- O `}` final fecha a classe.

### 2.6 Registrar a tag
```js
customElements.define('temp-gauge', TempGauge);
```
- **O que faz:** liga o nome da tag HTML à classe.
- **Onde:** depois da classe, no fim do arquivo.
- ⚠️ O nome **precisa ter hífen**.

### 2.7 Usar na página e ouvir o evento
```html
<temp-gauge temp="25"></temp-gauge>
<script type="module">
  import './temp-gauge.js';
  document.querySelector('temp-gauge')
    .addEventListener('too-hot', e => console.log('Too hot:', e.detail.temp));
</script>
```
- **O que faz:** coloca o componente na página (o atributo `temp="25"` vira o número 25) e reage quando o evento dispara.
- **Como:** o listener usa o **mesmo nome** do evento e lê os dados em `e.detail`.
- **Onde:** no `index.html`. O `type="module"` é obrigatório para usar `import`.

### 2.8 Variações que podem cair
- **Input de texto:**
  `<input .value=${this.name} @input=${e => this.name = e.target.value}>`
  Use `e.target.value`, não o elemento.
- **Dentro de outro componente Lit:**
  `<temp-gauge .temp=${this.t} @too-hot=${this.onHot}></temp-gauge>`
  O `.temp` passa o valor como número e o `@too-hot` ouve o evento.
- **Botão desabilitado por condição:** `<button ?disabled=${this.temp >= 40}>`.

### 2.9 Checklist antes de entregar
- A propriedade está em `static properties`?
- Chamei `super()`?
- O nome tem hífen?
- `@click=${this.fn}`, sem `()`?
- `new CustomEvent('nome', { detail: {...} })`, com a chave escrita **detail**?
- `this.dispatchEvent(...)`, a partir do próprio componente?
- O listener usa o mesmo nome e lê `e.detail.x`?

---

## 3. Pegadinhas das questões (pares que confundo)

| Isto | vs | Aquilo |
|---|---|---|
| **401**: não sei quem você é | | **403**: sei quem é, mas não pode |
| **autenticação**: quem é você? | | **autorização**: o que pode fazer? |
| `httpOnly`: o JS não lê o cookie (protege de XSS) | | `secure`: só manda via HTTPS |
| `SameSite=Strict`: nunca cross-site, nem link | | `Lax`: manda ao clicar num link, não manda em POST cross-site (é o padrão) |
| `SameSite=None` | | exige `secure` |
| `req.params` (`/:id`) | | `req.query` (`?x=1`), e os dois são **strings** |
| `req.body` | | só existe com `express.json()` |
| `z.object`: **remove** a chave extra | | `z.strictObject`: **rejeita** a chave extra |
| `safeParse`: devolve `{ success }` | | `parse`: **lança** erro |
| `.prop=${x}`: propriedade JS (mantém o tipo) | | `attr=${x}`: atributo HTML (string) |
| `@event=${fn}`: ouvir evento | | `?disabled=${bool}`: atributo booleano |
| dados **descem** como propriedades | | mudanças **sobem** como eventos |
| SSE: só servidor → cliente, `EventSource`, reconecta sozinho | | WebSocket: mão dupla, `101 Switching Protocols`, reconexão manual |
| SSE: `text/event-stream`, mensagem termina em linha em branco | | `res.write`, nunca `res.end` |
| TCP: confiável e ordenado (handshake SYN, SYN-ACK, ACK) | | UDP: rápido, sem garantia (vídeo, jogos, DNS) |
| **safe**: não altera nada (GET, HEAD) | | **idempotent**: repetir dá o mesmo resultado (GET, PUT, DELETE), e POST não é nenhum dos dois |
| TLS dá confidencialidade, integridade e autenticação do servidor | | **não** prova que o site é honesto nem esconde o IP |
| `fetch` rejeita só em falha de rede | | um 404/500 **resolve**, então cheque `res.ok` |
| JWT é **assinado**, não criptografado (qualquer um lê) | | a assinatura impede **alteração** |
| sessão: o servidor guarda o estado, logout funciona | | JWT: stateless, problema de revogação → access token curto + refresh token |
| **CSRF**: força uma ação usando o cookie da vítima | | **XSS**: injeta script; **SQLi**: altera a query |
| contra CSRF: token, SameSite, confirmação | | contra XSS: escapar, `textContent`, CSP; contra SQLi: query parametrizada, ORM |
| CORS é aplicado pelo **navegador** e só esconde a resposta | | **não** barra curl nem impede que o POST execute |
| **mass assignment**: cliente manda `role` | | conserta com schema de **entrada** estrito |
| **excessive data exposure**: API manda `passwordHash` | | conserta com schema de **saída** (allowlist) |
| **IDOR**: acessa o objeto de outro usuário | | falta autorização **por objeto** (a aula responde 404) |
| bcrypt é lento e tem salt (não se decifra) | | SHA-256 é rápido demais para senha |

---

## 4. Índice: onde procurar na prova

> Clique para abrir a seção da nota. No caderno, anote também o **número do slide** do LMS ao lado de cada linha.

**Rede e HTTP: Week 5**
- TCP, portas, UDP: [[Week 5 - How Web Apps Communicate#Ports and sockets]], [[Week 5 - How Web Apps Communicate#TCP: reliable delivery]], [[Week 5 - How Web Apps Communicate#TCP vs UDP]]
- Request e response: [[Week 5 - How Web Apps Communicate#Anatomy of a request]], [[Week 5 - How Web Apps Communicate#Anatomy of a response]]
- Métodos, safe e idempotent: [[Week 5 - How Web Apps Communicate#HTTP methods]], [[Week 5 - How Web Apps Communicate#Safe and idempotent]]
- Status e headers: [[Week 5 - How Web Apps Communicate#Status codes]], [[Week 5 - How Web Apps Communicate#Headers]], [[Week 5 - How Web Apps Communicate#Stateless HTTP]]
- Express básico: [[Week 5 - How Web Apps Communicate#Express routes]], [[Week 5 - How Web Apps Communicate#Route parameters]], [[Week 5 - How Web Apps Communicate#Accepting data: POST]], [[Week 5 - How Web Apps Communicate#Calling it with `fetch`]]
- HTTPS e TLS: [[Week 5 - How Web Apps Communicate#What TLS gives us]], [[Week 5 - How Web Apps Communicate#What TLS does NOT prove]], [[Week 5 - How Web Apps Communicate#The TLS handshake]], [[Week 5 - How Web Apps Communicate#Certificates]], [[Week 5 - How Web Apps Communicate#What HTTPS won't fix]]
- Polling: [[Week 5 - How Web Apps Communicate#Polling]], [[Week 5 - How Web Apps Communicate#Long polling]]
- SSE: [[Week 5 - How Web Apps Communicate#The event stream format]], [[Week 5 - How Web Apps Communicate#An SSE endpoint]], [[Week 5 - How Web Apps Communicate#Using `EventSource`]], [[Week 5 - How Web Apps Communicate#SSE: practical cautions]]
- WebSockets: [[Week 5 - How Web Apps Communicate#The upgrade handshake]], [[Week 5 - How Web Apps Communicate#Not a raw TCP socket]]
- Quando usar cada um: [[Week 5 - How Web Apps Communicate#Choosing a technique]]

**REST, Express e Zod: Week 6**
- Modelagem: [[Week 6 - Data Modelling, REST API Design, and Joi Validation#Relationships between entities]], [[Week 6 - Data Modelling, REST API Design, and Joi Validation#Normalization vs denormalization]]
- Endpoints: [[Week 6 - Data Modelling, REST API Design, and Joi Validation#REST endpoints for users]], [[Week 6 - Data Modelling, REST API Design, and Joi Validation#Express setup]], [[Week 6 - Data Modelling, REST API Design, and Joi Validation#Create a user (`POST /users`)]], [[Week 6 - Data Modelling, REST API Design, and Joi Validation#Delete a user (`DELETE /users/:id`)]]
- Princípios REST: [[Week 6 - Data Modelling, REST API Design, and Joi Validation#Consistent resource naming]], [[Week 6 - Data Modelling, REST API Design, and Joi Validation#HTTP status codes]]
- Zod: [[Week 6 - Data Modelling, REST API Design, and Joi Validation#Defining a schema]], [[Week 6 - Data Modelling, REST API Design, and Joi Validation#Validating data with `safeParse`]], [[Week 6 - Data Modelling, REST API Design, and Joi Validation#Nested object validation]], [[Week 6 - Data Modelling, REST API Design, and Joi Validation#Unions]]
- **Zod + Express (modelo da questão 1):** [[Week 6 - Data Modelling, REST API Design, and Joi Validation#Integrating Zod with Express]]

**Lit: Week 8 (ignore React)**
- Declarativo vs imperativo: [[Week 8 - Reactive Programming with Lit HTML and React#Declarative vs imperative]]
- lit-html: [[Week 8 - Reactive Programming with Lit HTML and React#Basic template]], [[Week 8 - Reactive Programming with Lit HTML and React#Reactive updates in Lit]]
- **Componente (modelo da questão 2):** [[Week 8 - Reactive Programming with Lit HTML and React#Lit component example]]
- Fluxo de dados e eventos: [[Week 8 - Reactive Programming with Lit HTML and React#Data flow example (Lit)]], [[Week 8 - Reactive Programming with Lit HTML and React#In Lit]], [[Week 8 - Reactive Programming with Lit HTML and React#Reactive styling example (Lit)]]
- Filho que dispara evento (resposta pronta): [[Week 8 - Reactive Programming with Lit HTML and React#Exercise 6 (Challenge): Write the missing Lit child]]

**Autenticação: Week 10**
- [[Week 10 - What is Authentication#Authentication vs authorization]]
- [[Week 10 - What is Authentication#Password hashing with bcrypt]]
- Cookies: [[Week 10 - What is Authentication#Session cookies vs JWTs]], [[Week 10 - What is Authentication#Cookie security flags]], [[Week 10 - What is Authentication#Setting an HttpOnly cookie in Express]]
- JWT: [[Week 10 - What is Authentication#Using JWT for stateless authentication]], [[Week 10 - What is Authentication#Protecting routes]]
- Autorização: [[Week 10 - What is Authentication#Role-based authorization middleware]], [[Week 10 - What is Authentication#Fine-grained claims: scopes]], [[Week 10 - What is Authentication#Refresh tokens]]

**CSRF, XSS e SQLi: Week 11**
- [[Week 11 - CSRF (Cross-Site Request Forgery)#Prevention overview]], [[Week 11 - CSRF (Cross-Site Request Forgery)#Token-based defense]]
- XSS: [[Week 11 - CSRF (Cross-Site Request Forgery)#Reflected XSS]], [[Week 11 - CSRF (Cross-Site Request Forgery)#Stored XSS]], [[Week 11 - CSRF (Cross-Site Request Forgery)#DOM-based XSS]]
- SQLi: [[Week 11 - CSRF (Cross-Site Request Forgery)#Safe example: parameterized queries]], [[Week 11 - CSRF (Cross-Site Request Forgery)#Prevention]]
- [[Week 11 - CSRF (Cross-Site Request Forgery)#Combined defense strategy]]

**Segurança de APIs: Week 12**
- Nunca confiar no cliente: [[Week 12 - Securing APIs and SPAs#The trust boundary]], [[Week 12 - Securing APIs and SPAs#These are UX, not security]]
- Mass assignment e exposure: [[Week 12 - Securing APIs and SPAs#Mass assignment]], [[Week 12 - Securing APIs and SPAs#Unknown properties in Zod]], [[Week 12 - Securing APIs and SPAs#Excessive data exposure]], [[Week 12 - Securing APIs and SPAs#Fix: an output schema]]
- Autorização: [[Week 12 - Securing APIs and SPAs#Function-level authorization]], [[Week 12 - Securing APIs and SPAs#Object-level authorization]]
- CORS: [[Week 12 - Securing APIs and SPAs#The Same-Origin Policy]], [[Week 12 - Securing APIs and SPAs#Preflight requests]], [[Week 12 - Securing APIs and SPAs#What CORS doesn't do]]
- Tokens: [[Week 12 - Securing APIs and SPAs#JWTs are signed, not encrypted]], [[Week 12 - Securing APIs and SPAs#Storing the token]], [[Week 12 - Securing APIs and SPAs#The revocation problem]], [[Week 12 - Securing APIs and SPAs#Sessions vs JWTs]]
- Defesa em profundidade: [[Week 12 - Securing APIs and SPAs#Content Security Policy]], [[Week 12 - Securing APIs and SPAs#Rate limits and size limits]], [[Week 12 - Securing APIs and SPAs#Errors leak information]]

**Seu código de lab no GitHub (permitido na prova):** Lab 4, onde o `index.js` tem Express + PUT validando o body + SSE.

#csd217 #finalexam #cheatsheet
