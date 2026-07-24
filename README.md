# Defumar Print Agent

Aplicativo desktop Windows para consultar a fila de impressao da plataforma Defumar Events e enviar fichas para impressoras instaladas no Windows, com foco inicial em impressoras termicas 80 mm como Elgin i9 USB.

## Arquitetura

```text
Defumar Backend ou mock local
        HTTPS/HTTP local
Defumar Print Agent (Electron)
        Windows Print Spooler
Impressora termica USB, ex: Elgin i9 80 mm
```

O aplicativo nao acessa PostgreSQL, nao guarda credenciais de banco e conversa apenas com API HTTP. Como nenhum backend Defumar foi encontrado neste workspace, o contrato esta isolado em `shared/apiClient.ts` e validado em `shared/types.ts` para ajuste quando o backend real estiver disponivel.

## Requisitos

- Windows 10 ou superior
- Node.js 22+
- Impressora instalada no Windows
- Para Elgin i9 USB: driver instalado e impressora visivel em Configuracoes do Windows > Impressoras e scanners

No PowerShell deste computador, `npm.ps1` pode estar bloqueado pela Execution Policy. Use `npm.cmd`.

## Desenvolvimento

```bash
npm.cmd install
npm.cmd run mock
npm.cmd run dev
```

Scripts disponiveis:

- `npm run dev`: Vite + Electron
- `npm run typecheck`: TypeScript
- `npm run lint`: ESLint
- `npm test`: testes unitarios
- `npm run build`: build local sem instalador final
- `npm run dist`: gera instalador Windows em `release/`
- `npm run mock`: backend mock em `http://127.0.0.1:3333`

## Configuracao

Na primeira tela:

- URL da API: use `http://127.0.0.1:3333` durante desenvolvimento
- Token do dispositivo: qualquer valor para mock local
- Nome amigavel: nome do ponto de impressao
- Intervalo: padrao `3000`

O token e salvo pelo main process usando `safeStorage` do Electron quando disponivel no Windows. O renderer nao tem acesso a filesystem, comandos arbitrarios ou Node.js.

## Mock local

O mock implementa:

- `GET /devices/print-jobs/pending`
- `PATCH /devices/print-jobs/:printJobId/printed`
- `PATCH /devices/print-jobs/:printJobId/error`
- `POST /mock/jobs`
- `POST /mock/offline?value=true|false`
- `POST /mock/error?value=true|false`
- `POST /mock/duplicate?value=true|false`
- `GET /mock/state`

Ele permite criar trabalhos, simular servidor offline, erro 500 e trabalho duplicado.

## Selecao da Elgin i9

1. Instale o driver Elgin i9 no Windows.
2. Confirme que a impressora aparece no Windows Print Spooler.
3. Abra `Impressoras` no Defumar Print Agent.
4. Selecione a impressora pelo nome registrado no Windows.

A primeira versao nao depende de VID/PID USB. A impressora e identificada apenas pelo nome exposto pelo Windows.

## Teste de impressao

Depois de selecionar a impressora, clique em `Testar impressao`. O app gera HTML termico 80 mm e chama `webContents.print` com:

- `silent: true`
- impressora selecionada em `deviceName`
- margens pequenas
- preto e branco

O trabalho so e marcado como impresso depois que o comando de impressao e aceito pelo Electron/Windows.

## Polling e idempotencia

O poller:

- busca a fila a cada 3 segundos por padrao
- nao inicia nova busca enquanto a anterior esta em andamento
- processa um trabalho por vez
- mantem IDs em processamento
- mantem IDs concluidos recentemente
- aplica atraso progressivo em falhas consecutivas
- volta ao intervalo normal quando a API responde
- em erro de impressao, envia `PATCH /error` com erro sanitizado e limitado

## Logs

Os logs ficam em armazenamento local do app e tambem no arquivo gerenciado por `electron-log`. A tela de logs mostra:

- horario
- tipo
- mensagem
- ID do trabalho
- status
- erro sanitizado

O limite local e de 1000 entradas para evitar crescimento indefinido. Tokens sao removidos das mensagens de erro antes de persistir.

## Seguranca

- `contextIsolation` ativado
- `nodeIntegration` desativado no renderer
- IPC com allowlist no preload
- token nao e logado
- dados da API sao validados com Zod
- templates escapam texto do pedido
- HTML do backend nao e executado
- URL sem HTTPS fora de localhost gera aviso visual

## Build e instalador

```bash
npm.cmd run typecheck
npm.cmd test
npm.cmd run dist
```

O instalador `.exe` sera gerado em `release/` via `electron-builder` com atalho no menu iniciar e desktop. O icone provisório esta em `assets/icon.svg`; substitua por um `.ico` de producao e configure `build.win.icon` quando o arquivo final existir.

## Pontos que dependem do backend real

- formato final do corpo de `GET /devices/print-jobs/pending`
- campos obrigatorios do print job
- headers alem de `Authorization: Bearer DEVICE_TOKEN`
- codigos HTTP especificos
- politica oficial de retry e idempotencia servidor
- resposta esperada dos `PATCH /printed` e `/error`
- payload exato de erro aceito pelo backend
- autenticacao de pareamento versus token ja emitido
- organizacao, setor e metadados do dispositivo retornados pela API

## Solucao de problemas

- Impressora nao aparece: reinstale o driver e confirme no Windows.
- Nada imprime: verifique se a impressora selecionada esta online e se aceita trabalhos do spooler.
- Erro de token: configure novamente o token na tela de configuracoes.
- API offline: use o mock local ou confirme URL, firewall e certificado HTTPS.
- PowerShell bloqueia npm: use `npm.cmd`.

## Evolucao planejada

A camada `PrinterService` esta concentrada no main process e pode ser extraida para adicionar RAW ESC/POS, Ethernet, serial, IP, gaveta de dinheiro, corte parcial e corte total sem alterar o renderer.
