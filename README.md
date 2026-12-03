# Agente de IA agendamento de consultas: o que ele resolve, quanto custa e quando não vale a pena? (planos do CloseBot, preços em dólar e checklist de LGPD)

Um agente de IA para agendamento de consultas responde em segundos, olha a agenda real e deixa a consulta registrada no sistema. Três tarefas resumem o que ele tira da recepção: consultar a disponibilidade verdadeira, criar o agendamento e cuidar da confirmação e do reagendamento.

Antes de entrar nos planos, vale ter uma referência de quanto uma clínica gasta hoje só para manter ferramentas separadas. Chatbots externos ficam entre R$ 200 e R$ 800 por mês; plataformas de WhatsApp, entre R$ 300 e R$ 1.500; sistemas de agendamento avulsos, entre R$ 150 e R$ 500; CRMs com automação, entre R$ 200 e R$ 1.000; e integradores como o Zapier, entre R$ 100 e R$ 300. São faixas que a ZenClinic lista no próprio site como comparação de mercado, não uma tabela oficial de preços.

A seguir estão os planos do CloseBot com os valores que a empresa publica, a diferença real entre chatbot e agente, o passo a passo de uma marcação e o que conferir antes de assinar.

> **Resumo para quem decide rápido:** o CloseBot é um agente de IA que qualifica contatos e marca compromissos por texto, integrado a CRMs como HubSpot e GoHighLevel. O plano gratuito inclui 100 respostas de IA por mês. Os pagos começam em US$ 97/mês no Business e US$ 397/mês no Agency, com 7 dias de teste. Para uma clínica pequena que só quer parar de perder mensagem fora do horário, o gratuito já mostra se o fluxo funciona. 👉 [Ver os planos e preços atuais do CloseBot](https://closebot.com/plans?fpr=li87)

## Planos e preços do CloseBot

O CloseBot trabalha com três faixas: uma gratuita para testar, uma para empresas que usam o agente no próprio funil e uma para agências que revendem o serviço com marca própria.

| Plano | O que inclui | Preço | Cobrança | Contratar |
| --- | --- | --- | --- | --- |
| **Free** | 100 respostas de IA por mês, mais de 15 templates, biblioteca de conhecimento de 1 MB | US$ 0 | Mensal | [Começar no plano gratuito](https://closebot.com/plans?fpr=li87) |
| **Business** | A partir de 500 mensagens por mês, com teto ajustável; mesmos agentes, canais e integrações do Agency, apontados para o seu próprio pipeline | a partir de US$ 97/mês (ou US$ 81/mês no plano anual) | Mensal ou anual | [Ver o plano Business](https://closebot.com/plans?fpr=li87) |
| **Agency** | Portal white label para clientes, assentos de equipe ilimitados, revenda de todos os custos e US$ 0,012 por mensagem | US$ 397/mês (ou US$ 331/mês no plano anual), mais US$ 0,012 por mensagem | Mensal ou anual | [Ver o plano Agency](https://closebot.com/plans?fpr=li87) |

Os planos pagos incluem 7 dias de teste. O valor do Business sobe conforme o número de respostas de IA contratadas, então os US$ 97 são o piso da faixa, não um preço fixo.

**Parâmetros que mudam a conta:**

- **Mensagens:** o Free tem teto de 100 respostas por mês e cobra US$ 0,08 por mensagem excedente. No Business, o teto começa em 500 e pode ser elevado; acima do limite, a cobrança extra sai da carteira do plano.
- **Custo de IA:** no modelo atual, o CloseBot não cobre o gasto com provedores de IA. Você conecta sua própria chave de API, e o consumo de tokens é pago à parte.
- **Biblioteca de conhecimento:** o Free fica limitado a 1 MB. A cobrança considera só o texto efetivamente carregado, o que dá cerca de mil páginas por MB.
- **Canais:** o agente atende por texto nos canais que a conta conectada suporta, o que na prática inclui SMS, e-mail, chat no site, Facebook Messenger, Instagram e WhatsApp. Ele não faz ligação telefônica.

## O que um agente de IA para agendamento faz na prática

Ele conversa em linguagem natural e executa a tarefa no sistema. No dia a dia de uma clínica, isso aparece em quatro situações: paciente que escreve às 21h de sábado e já recebe os horários da semana; encaixe ou troca de última hora, sem sobrepor outro paciente; falta que vira novo agendamento no mesmo dia ou no seguinte; e orçamento de tratamento que ficou sem resposta e é retomado dias depois.

A parte que interessa para quem está comparando soluções é o que acontece no fim da conversa. Um chatbot encerra o fluxo com um "a recepção confirma para você". Um agente encerra com a consulta na agenda, o paciente com o endereço no celular e o status atualizado no sistema.

## Chatbot e agente de IA: a diferença aparece no fim da conversa

A distinção não está no tom da resposta nem no uso de linguagem natural. Está em seis pontos objetivos, e o último é o que decide a compra.

| Critério | Chatbot | Agente de IA |
| --- | --- | --- |
| Como responde | Botões e frases definidas previamente | Linguagem natural, adaptada à pergunta |
| Executa ações no sistema | Não; alguém conclui depois | Sim; marca, confirma e remarca |
| Acesso à agenda real | Raramente | Sim, atualizado a cada consulta |
| Follow-up e continuidade | Para quando o fluxo termina | Volta a falar com faltosos e orçamentos |
| Histórico registrado | Fica na conversa | Fica na ficha do paciente |
| Passagem para atendimento humano | Depende de alguém acompanhar | Automática, por regras da clínica |

Se o fornecedor não consegue dizer em qual sistema o agente grava a consulta e como ele lê os horários livres, o produto é um chatbot com nome novo.

## Como uma consulta é marcada do começo ao fim

O caminho é sempre parecido. O paciente manda mensagem no WhatsApp; o agente identifica a intenção e pergunta especialidade, profissional e período; consulta a agenda em tempo real, respeitando janelas, bloqueios e duração de cada procedimento; oferece duas ou três opções concretas ("terça às 14h, quarta às 9h ou sexta às 16h"); cria a consulta no sistema ao receber a escolha e envia confirmação com endereço e mapa; na véspera, manda lembrete, pede confirmação e atualiza o status.

O que separa uma implementação boa de uma ruim está no terceiro passo. Um agente só acerta o horário se tiver uma ferramenta de consulta de disponibilidade ativa e ligada a um calendário configurado. Sem isso, ele não tem de onde tirar os horários e passa a inventar.

## Por que alguns agentes inventam horário (e como testar antes de publicar)

Em plataformas que expõem as ferramentas separadamente, como o Omnifox, a documentação é explícita: existem duas ferramentas nativas que andam juntas. Uma consulta os horários realmente livres para uma data ("a IA nunca inventa horários: ela pergunta antes"). A outra reserva um horário específico e só deve ser usada depois que o cliente confirmou uma opção oferecida, com validação de conflito feita no servidor.

O erro clássico é ativar a ferramenta de agendamento sem a de consulta. Aí o agente chuta horários. Outro erro é não configurar nenhum calendário: o sistema devolve "Nenhum calendário configurado" e nada é marcado. Há ainda o caso de duas pessoas pegarem o mesmo horário ao mesmo tempo: a reserva retorna "Horário ocupado", que é a proteção anticonflito funcionando, e o agente precisa oferecer outra opção em vez de insistir.

A instrução que a própria documentação recomenda é direta: "Quando o cliente quiser uma consulta, verifique a disponibilidade do dia pedido, ofereça 2 ou 3 opções e só agende quando ele confirmar uma." Vale pedir também que o agente repita data e hora antes de reservar, para evitar consulta marcada por mal-entendido.

Antes de ligar para pacientes reais, use o testador (sandbox) do agente. Peça uma consulta para amanhã e confira duas coisas: se as opções oferecidas são reais e se, ao escolher uma, o compromisso aparece na agenda. Se o agente inventar horário ou não registrar nada, o problema é de configuração, não de IA.

Se o seu gargalo é só mensagem sem resposta fora do horário, resolver a consulta de disponibilidade e o registro no sistema vale mais do que contratar o plano mais caro. 👉 [Testar o agente do CloseBot no plano gratuito](https://closebot.com/plans?fpr=li87)

## O que configurar antes de ligar o agente

Cinco decisões precisam estar tomadas antes da primeira conversa real.

1. **Regras da agenda.** Quanto tempo leva cada procedimento, quais profissionais e turnos o agente pode preencher e como funcionam os encaixes. Sem esses parâmetros, o agente pode enfiar um canal em uma janela de 20 minutos ou lotar o turno errado.
2. **O que só pode ser marcado após avaliação.** Cirurgia de implante e procedimentos parecidos entram nessa lista. O agente agenda a avaliação, não o procedimento.
3. **Número oficial e integração.** O atendimento tem que sair do WhatsApp oficial da clínica, nunca de celular pessoal. O agente precisa ler e gravar na agenda e na ficha do paciente; se não gravar, a recepção volta a copiar tudo à mão.
4. **Gatilhos de transferência para humano.** Defina o que aciona a passagem: pedido fora do padrão, menção a valor, dor ou urgência, paciente pronto para aprovar tratamento. Dá para direcionar para um cargo específico, como coordenação comercial.
5. **Limite de follow-up.** Para orçamento sem resposta, estabeleça número máximo de tentativas e intervalo entre elas. Sem teto, a retomada vira cobrança insistente.

## LGPD: dados de saúde são sensíveis

Nome, telefone e histórico clínico são dados pessoais protegidos pela LGPD (Lei nº 13.709/2018), e informação de saúde entra na categoria de dados sensíveis. Na prática, isso significa três cuidados: prefira soluções que rodem dentro do sistema da clínica, com permissão por usuário e prontuário em conformidade; não cole dados de pacientes em ferramentas de IA abertas ao público; e verifique se o fornecedor trata os dados conforme a lei, não só se promete segurança no material de vendas.

O CloseBot declara conformidade com HIPAA e GDPR, o que ajuda em mercados regulados, mas a responsabilidade pelo tratamento dos dados de pacientes no Brasil continua sendo da clínica.

## Quanto custa montar isso com ferramentas separadas

Voltando às faixas do início: uma clínica que junta chatbot, plataforma de WhatsApp, sistema de agendamento, CRM e integrador pode somar de R$ 950 a R$ 4.100 por mês, dependendo do tamanho de cada ferramenta. É uma conta de ordem de grandeza, feita com os intervalos que fornecedores de prontuário usam como comparação, não um orçamento fechado.

O CloseBot entra como uma peça dessa pilha, não como substituto de todas. Ele é um agente de vendas e agendamento que se conecta a um CRM, e não um sistema de gestão de clínica: não tem prontuário, financeiro nem controle de estoque. Para uma clínica, isso quer dizer que ele precisa conversar com a agenda e o CRM que você já usa. O ganho vem de eliminar a ferramenta de chatbot e o trabalho manual de marcação, não de substituir o sistema clínico.

Para quem quer o custo mais previsível, o plano Business inclui as mensagens no preço e só cobra excedente acima do teto. 👉 [Comparar o custo do Business com o que você paga hoje](https://closebot.com/plans?fpr=li87)

## Como saber se o agente está funcionando

Cinco números respondem a pergunta, e nenhum deles depende de relatório bonito.

- **Tempo médio de resposta:** quanto o paciente espera até o primeiro retorno. Se ainda passa de meia hora no horário comercial, o agente não está cobrindo o que devia.
- **Taxa de confirmação:** a parcela de consultas confirmadas antes do dia. Queda aqui costuma indicar lembrete mal configurado ou mensagem no tom errado.
- **Taxa de faltas:** se os lembretes estão surtindo efeito. Sem melhora depois de duas semanas de lembrete automático, revise o intervalo e o canal.
- **Reagendamentos recuperados:** quantas faltas voltaram para a agenda. Se o número é zero, o fluxo de retomada não foi ativado.
- **Orçamentos convertidos:** quantos planos de tratamento viraram procedimento. Esse é o indicador que liga o agente à receita, e o que costuma ficar de fora das métricas de atendimento.

## Quando não vale a pena contratar

Um agente de IA não resolve tudo, e há casos em que ele cria trabalho em vez de tirar.

Clínica com volume muito baixo de mensagens, que atende todo mundo por telefone e tem agenda previsível, não vai recuperar o custo de configuração e supervisão. Quem depende de reagendamento fixo, como retorno de tratamento, tem pouco a ganhar com um agente de captação. Quem não tem agenda eletrônica para conectar precisa resolver isso antes. E quem não tem ninguém disponível para assumir as conversas transferidas vai perder justamente os casos que mais importam.

Nesses cenários, o caminho é mais barato: resposta automática para horário de funcionamento e endereço, lembrete manual na véspera e uma planilha de faltas revisada toda semana. O agente entra depois, quando o volume justificar.

## Qual plano escolher

A decisão segue o uso, não o tamanho da clínica.

**Só quer testar se o fluxo de marcação funciona?** Free, com 100 respostas por mês. Dá para validar a conversa, a consulta de horário e o registro antes de pagar qualquer coisa.

**Vai usar o agente no próprio funil, com agenda e CRM já definidos?** Business, a partir de US$ 97/mês. É o plano para clínica, consultório e operação de serviços que precisa de volume maior que 100 mensagens e quer as mensagens incluídas no preço.

**É agência, atende vários clientes e quer revender com marca própria?** Agency, US$ 397/mês mais US$ 0,012 por mensagem, com portal white label e assentos ilimitados. Só compensa se você já tem carteira de clientes para diluir o custo.

Antes de assinar, confirme duas coisas no seu cenário: se o CRM e a agenda que você usa estão entre as integrações disponíveis (HubSpot, GoHighLevel ou conector customizado) e se o volume mensal de mensagens cabe no teto do plano escolhido, porque o excedente é cobrado à parte.

👉 [Escolher o plano do CloseBot e começar pelos 7 dias de teste](https://closebot.com/plans?fpr=li87)
