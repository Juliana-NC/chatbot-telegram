# Chatbot Telegram - Consulta de Temperatura

## Descrição

Este projeto consiste em um chatbot integrado ao Telegram, desenvolvido utilizando o n8n e a API OpenWeather.

O chatbot recebe o nome de uma cidade enviada pelo usuário, com a indicação do estado em que se localiza, verifica se a cidade pertence ao estado, consulta a temperatura atual na API da OpenWeather e retorna o resultado diretamente na conversa do Telegram.

A versão do n8n utilizada é 2.45.7

## Tecnologias utilizadas

- n8n
- Telegram Bot API
- OpenWeather API
- HTTP Request
- Workflow Automation

## Funcionamento

1. O usuário envia uma mensagem com o nome da cidade e o estado. (Ex.: São Paulo,SP)
2. O Telegram Trigger recebe a mensagem.
3. O nó Edit Fields (Formatar entrada) 
   - captura e normaliza o texto armazenando-o na variável
     - `queue`(sem acentos, minúscula, sem espaços sobrando), 
     - `uf` 
     - `chatId`
4. O nó IF (Entrada válida)
   - verifica se a mensagem enviada tem o nome da cidade e o estado, se não tiver
     - recusa e manda para o nó da mensagem de erro. 
     - Se tiver
       -  cidade e UF vai para o geocodificador
5. O primeiro nó HTTP Request 
     - geocodifica a cidade (transformar uma descrição textual de local em coordenadas geográficas, latitude e longitude) - `GET /geo/1.0/direct` com até 5 resultados 
6. O nó Edit Field (Selecionar cidades)
    -  escolhe o resultado do Brasil cujo estado corresponde à UF indicada
7. O nó IF (cidade encontrada?)
    - prossegue se o estado retornar um valor numérico de latitude
    - se não houver resultado no estado, envia o erro
8. O nó HTTP Request consulta a API OpenWeather  
    - procurar a temperatura do local - `GET /data/2.5/weather` por `lat`/`lon` e com
      - `queue=mensagem formatada`
      - `units=metric`
      - `lang=pt_br` 
      - `appid={{ $env.OPENWEATHER_API_KEY }}` 
9. O nó IF(resposta válida?) 
    - valida o retorno da resposta da API. 
      - Exige status 200 e verifica se a temperatura recebida da API OpenWeather é realmente um número. 
10. Se a cidade for encontrada, o nó Edit Field (Montagem da resposta)
    - 	Arredonda a temperatura e monta o texto
11. Se houver erro
    - o chatbot manda a mensagem de erro.


## Como importar o workflow

1. Acesse sua plataforma n8n.
2. Clique em Workflows.
3. Selecione Import from File.
4. Escolha o nome do arquivo `workflow-telegram-chatbot.json`.
5. Salve o workflow.

## Configuração das credenciais

### Telegram

1. Crie um bot utilizando o BotFather no Telegram.
2. Copie o token fornecido.
3. No n8n, acesse Credentials.
4. Crie uma credencial do tipo Telegram API.
   -  No campo *Access Token*, mude para *Expression* e use `{{ $env.TELEGRAM_BOT_TOKEN }}`.
5. Selecione essa credencial nos três nós do Telegram (Trigger e Send Message)
6. Insira o token do bot nas variavéis de ambiente dentro do n8n, no docker 
   - Docker Desktop 
     - Portainer 
       - Stack 


O token deve ser armazenado de forma segura nas credenciais do n8n, nunca diretamente no JSON exportado.

### OpenWeather

1. Acesse [https://openweathermap.org/api](https://openweathermap.org/api).
2. Crie uma conta.
3. Gere uma chave de API.
4. Configure a variável de ambiente no ambiente de execução do n8n no docker, dentro da stack do Portainer.
5. A OpenWeather não precisa de credencial: o nó lê `OPENWEATHER_API_KEY` do ambiente.
6. Salve e clique em **Publish** (ative o workflow).

O HTTP Request utiliza a expressão:

`{{ $env.OPENWEATHER_API_KEY }}`

### Como inserir as credenciais no Portainer (Docker Desktop)

- Abra o Portainer no docker desktop, selecione o ambiente local e entre em Stacks
  - Stack existente: clique no n8n, abra a aba Editor 
    - Adicione as espressões (sem valor ainda) no n8n editor e no worker (caso tenha os dois ambientes)
      - OPENWEATHER_API_KEY=${OPENWEATHER_API_KEY}
      - TELEGRAM_BOT_TOKEN=${TELEGRAM_BOT_TOKEN}
    - Depois role até o Environment variables
      - Preencha o name (indicado entre as chaves) e value, sem aspas nem espaços. (token/chave copiado)
      - Depois de alterar, clique em Update the stack.


## Formato da mensagem

- O usuário deverá enviar a cidade no seguinte formato:
  - `Cidade,UF` 
    - Exemplo: `Palmas,TO`

### Formatos aceitos

- A UF é obrigatória e o `BR` é opcional: `São Paulo,SP` e `São Paulo,SP,BR` são aceitos.
- O bot confere se a cidade fica no estado informado, então `São Paulo,AC` é recusado.

## Exemplos de respostas

- Sucesso:
  - 🌤️ A temperatura em Palmas é de 29°C.
- Erro:
  - ❌ Cidade não encontrada. Use o formato Cidade,UF (ex.: São Paulo,SP,BR).

## Segurança

- As credenciais do Telegram e a chave da OpenWeather não devem ser armazenadas diretamente no arquivo JSON do workflow.

- As credenciais devem ser configuradas no ambiente do n8n.

## Arquivos do projeto

- `workflow-chatbot-telegram.json`
- `README.md`
