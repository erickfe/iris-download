# Guia da Íris

## 1. Instalação
1. Baixe o instalador: https://github.com/erickfe/iris-download/releases/latest/download/Iris-Setup.exe
2. Abra o arquivo. O Windows pode mostrar **"O Windows protegeu o computador"** (o instalador ainda não tem assinatura digital): clique em **Mais informações → Executar assim mesmo**.
3. Escolha a pasta (ou deixe a padrão) e clique em **Instalar**. Atalhos são criados na Área de Trabalho e no Menu Iniciar.
4. A Íris abre sozinha e inicia junto com o Windows (dá para desligar em Configurações).

> Se o **Controle Inteligente de Aplicativos** do Windows 11 bloquear a instalação, ele precisa estar desligado (Segurança do Windows → Controle de aplicativos e navegador).

### Atualizações automáticas
A Íris procura versões novas sozinha (ao abrir e a cada 4 horas) e baixa em segundo plano. Quando estiver pronta, aparece na ilha **"Íris X pronta"**: clique em **Reiniciar agora**, ou em **Depois** — aí ela atualiza na próxima vez que for fechada. Suas tarefas, memórias e configurações são mantidas.

## Ativação (primeira vez)
Ao abrir a Íris pela primeira vez aparece a tela **Ative a sua Íris**:
1. Digite o **e-mail usado na compra**.
2. Digite o **código do pedido**, que está no e-mail "Compra aprovada" da Kiwify (ou em Minhas compras na Kiwify).
3. Clique em **Ativar**. Pronto, ela reinicia liberada.

Cada licença funciona em até **2 computadores**. Sem internet ela continua funcionando por até 7 dias. Se trocar de computador e der limite, fale com o suporte para liberar: efdarkstudio+iris@gmail.com

## 2. Primeira configuração (2 minutos)
Na primeira vez abre a tela de **Boas-vindas**, em 3 passos:
1. **Como quer ser chamado:** "senhor", "senhora" ou pelo nome.
2. **Qual inteligência (IA) usar.** O jeito mais fácil e grátis é o **Google Gemini**: clique em *Obter chave*, crie a chave em https://aistudio.google.com/apikey, cole e clique em *Testar e continuar*. Depois, em Configurações → Inteligência, você também pode usar **ChatGPT Plus** (login na sua conta), **Groq** (grátis), **OpenAI** ou **Anthropic**.
3. **Voz:** ouça e escolha. A recomendada é a **Kore**. Veja abaixo, em "Como a voz funciona", por que às vezes ela pode falar com outra voz.

Depois, em **Configurações**, vale preencher:
- **Seu nome** e **cidade** (clima e alerta de chuva).
- **Chave do Groq** (grátis), para ela entender sua voz mais rápido.

Tudo pode ser mudado depois em **Configurações**. Suas chaves ficam criptografadas no seu PC.

## 3. Como usar
### Falar com a Íris
- Diga **"Íris"** (ou **segure o olho da ilha** meio segundo) e faça o pedido (ex.: *"Íris, toca minha playlist de estudo"*).
- Ou aperte **Alt + Shift + Espaço** para falar, **Alt + Espaço** para escrever.
- Para interromper enquanto ela fala, diga "Íris" de novo.

### A ilha (Dynamic Island)
- Fica no topo da tela, mostrando só o olho da Íris. Na Área de Trabalho ela aparece; com outros programas abertos, **encoste o mouse no topo central** que ela desce.
- **Clique na ilha** para abrir o painel com todas as seções. O botão de **duas setas** abre a janela completa.
- Arraste a ilha para mudar de lugar (topo ou rodapé).

### Exemplos de pedidos
| Você diz | O que acontece |
|---|---|
| "Bom dia" | Relatório: hora, clima, tarefas e notícias |
| "Me lembra de ligar pro João às 15h" | Cria um lembrete |
| "Adiciona comprar pão nas tarefas" | Cria uma tarefa |
| "Modo estudo" | Executa a rotina |
| "Verifica meu PC" | Check-up do computador |
| "Organiza meus downloads" | Separa arquivos em pastas (dá para desfazer) |
| "Cola aquele link de ontem" | Busca nos copiados |
| "O que tem na minha tela?" | Analisa a tela |
| "Grava a tela" / "para de gravar" | Grava e salva o vídeo |
| "Onde eu parei?" | Mostra e reabre o que você usava |
| "Minha música preferida é…" | Ela guarda e toca no fim do relatório |

### Atalhos
| Atalho | Função |
|---|---|
| Alt + Shift + Espaço | Falar |
| Alt + Espaço | Escrever |
| Ctrl + Alt + I | Janela completa |
| Ctrl + Alt + D | Ditado (escreve onde está o cursor) |
| Ctrl + Alt + S | Recortar a tela e perguntar |
| Ctrl + Alt + R | Gravar / parar gravação |

Todos podem ser trocados em Configurações → Atalhos.

### Google Agenda (opcional)
Ilha → **Agenda** (ou Ajustes) → **Conectar Google Agenda**. No Google Agenda pelo computador: ⚙ Configurações → clique na sua agenda → copie o **"Endereço secreto no formato iCal"** e cole na Íris. Seus eventos aparecem no calendário (somente leitura).

## Como a voz funciona
- As vozes **Gemini** (Kore, Aoede, Leda…) são as mais naturais. Elas vêm do Google, levam cerca de 2 segundos e têm uma **cota grátis por dia**.
- Para a Íris nunca ficar muda, ela usa uma **voz reserva** (Francisca, Antônio ou Thalita — grátis, ilimitadas e instantâneas) quando:
  1. a cota grátis do dia acabou (volta no dia seguinte);
  2. a internet ou o Google falharam;
  3. a opção **Resposta instantânea** está ligada (frases novas saem na reserva para responder mais rápido).
- Frases que ela já falou ficam guardadas e saem **sempre** na voz escolhida — por isso, no mesmo dia, você pode ouvir as duas vozes.
- **Quer só a voz escolhida?** Em Configurações → Voz, ligue **Somente a voz escolhida**. Ela nunca troca de voz: se a voz escolhida não estiver disponível naquele momento, a Íris responde só por texto na ilha.
- As vozes **Neurais** (motor "Neural") são grátis e ilimitadas: escolhendo uma delas, a Íris fala sempre com ela.

## Configurações e desinstalação
- Nada é salvo até você clicar em **Salvar** no topo de Configurações (ou **Descartar** para desfazer). Se sair com alterações pendentes, a Íris pergunta se você quer salvar.
- **Procurar atualização:** Configurações → Sistema.
- **Desinstalar:** Configurações → Sistema → **Desinstalar**. Você escolhe se apaga também suas memórias, tarefas e configurações. (Também dá pelo Windows: Configurações → Aplicativos → Íris → Desinstalar.)

## 4. Privacidade
- Tudo fica no seu PC, em `%APPDATA%\ÍRIS`. Suas chaves são criptografadas pelo Windows.
- Áudio e textos vão apenas para o provedor de IA que **você** escolheu.
- "Copiados" não guarda senhas nem chaves; pode ser desligado.
- Para apagar tudo: desinstale e apague a pasta `%APPDATA%\ÍRIS`.

## 5. Problemas comuns
- **Ela não me ouve:** confira se o microfone está liberado em Configurações do Windows → Privacidade → Microfone, e se o microfone padrão é o certo.
- **Voz robótica/diferente:** a cota grátis da voz Kore acabou no dia; ela volta no dia seguinte.
- **"Escolha um modelo":** vá em Configurações → Inteligência e escolha um modelo da lista.
- **A ilha sumiu:** encoste o mouse no topo central da tela, ou vá para a Área de Trabalho.

## Novidades da 1.5
- Ativação com o e-mail da compra e o código do pedido.
- Importar pack de rotinas.

## Novidades da 1.3
- Ela só começa a ouvir quando você diz **"Íris"** (antes, às vezes ativava sozinha com outros sons).
- Usa bem menos memória RAM e se mantém estável mesmo ligada por dias.
- Explicação clara de como a voz funciona e opção **Somente a voz escolhida**.
- Botão **Salvar** nas Configurações e botão **Desinstalar**.

## Novidades da 1.2
- **Atualização automática:** novas versões chegam sozinhas.
- Agora com **instalador** (atalhos na Área de Trabalho e no Menu Iniciar).

## Novidades da 1.1
- **Segure o olho para falar:** segure a ilha por meio segundo e ela começa a ouvir.
- **Mais paciência:** depois de "Íris", ela espera mais você começar e aceita pausas no meio da frase.
- **Rotinas:** arraste os passos pela alça (⠿) para mudar a ordem.
- **Foco na ilha:** com o modo foco ligado, a ilha mostra o cronômetro regressivo (■ para parar).
- **Meu PC → Otimizar tudo:** limpa temporários e lixeira de uma vez (ou diga "otimiza meu PC").
- **Widget Meu PC:** nota de saúde do computador na área de trabalho.
- A ilha sempre começa no topo central do monitor principal.
