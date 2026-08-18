# Motor-Sniper-2.0-Engenharia-de-Trading-Algor-tmico-e-IA-notebooklm
O Motor Sniper (Bybit V5)  integra o método Turtle , Fibonacci Exponencial  e Liquidez/Smart Money . Usa anatomia de candles para convicção , Stop Loss dinâmico via ATR  e Feedback Loop para aprendizado da IA sobre pesos evolutivos
Este repositório documenta o estudo aprofundado e o aprimoramento técnico do robô de trading Motor Sniper (Bybit V5)
. O objetivo central foi integrar conceitos clássicos de Trend Following (seguidores de tendência), como o método dos Turtle Traders
, com análises modernas de Smart Money Concepts (SMC), Liquidez Institucional
 e a anatomia avançada de candles
.
O projeto visa transformar o Motor Sniper de um executor de sinais técnicos simples em um sistema robusto de "Segundo Cérebro", capaz de ler o contexto do mercado (dominância e convicção) antes de executar ordens
.
2. Curadoria de Fontes
As fontes selecionadas para este estudo cobrem desde a psicologia e disciplina do trading até a matemática por trás dos indicadores:
A Estratégia de Richard Dennis: Vídeo detalhando o experimento Turtle Traders e as regras de rompimento de 20 e 55 dias
.
Fibonacci: O Curso Definitivo: Guia sobre retrações e extensões alternadas para definição de alvos técnicos
.
Master Liquidity Concepts: Treinamento sobre BSL (Buy Side Liquidity) e SSL (Sell Side Liquidity) para identificação de armadilhas do mercado
.
Todo Candle conta uma História: Análise comportamental da amplitude e sombras das velas
.
Planta do Projeto — Motor Sniper: Documentação técnica da arquitetura Bybit V5 do robô
.
3. Engenharia de Prompts e "Cicatrizes"
Nesta fase, documentamos o processo de "diálogo" com a IA para converter teoria de trading em código Python funcional.
O Prompt de Ouro: "O Segundo Cérebro"
Pergunta Estratégica: "Como integrar o Stop Loss baseado em ATR de Richard Dennis com o filtro de liquidez institucional no motor Sniper?"
Variação Testada: Inicialmente, solicitamos apenas a lógica de rompimento. A resposta foi genérica. Refinamos o prompt exigindo o uso de Fibonacci Exponencial e Liquidity Sweeps para evitar entradas em topos
.
Dificuldades (Cicatrizes): O maior desafio foi garantir que o robô não "escalpasse o lucro" prematuramente
. Foi necessário instruir a IA a ignorar reversões de 1 minuto e focar em fechamentos de 5 minutos com volume 2.2x acima da média para saídas de tendência
.
4. Miniguia de Estudo (Entrega Final)
Resumos Estruturados
Estratégia Turtle: Foco em breakouts de máxima de 20 períodos para curto prazo e 55 para longo prazo
. Saída técnica no rompimento da mínima de 10 dias
.
Gestão de Risco ATR: O Stop Loss nunca é fixo; ele é dinâmico, posicionado em 2x o valor do ATR (Average True Range) para absorver a volatilidade natural do ativo
.
Anatomia do Candle: A Amplitude define a dominância, enquanto o Corpo define a convicção
. O robô deve filtrar candles de "dúvida" (pequenos e com sombras longas)
.
Glossário de Conceitos
ATR (Average True Range): Indicador que mede a volatilidade média do mercado
.
BSL / SSL (Buy/Sell Side Liquidity): Agrupamento de ordens acima de topos e abaixo de fundos que o "Smart Money" usa para ganhar liquidez
.
Fair Value Gap (FVG): Falha na entrega de preço que atua como imã para o retorno do mercado
.
Profit Shield: Funcionalidade do Motor Sniper que move o Stop Loss para o lucro (piso de +80% ROI) assim que o alvo inicial é atingido
.
Prompts Reutilizáveis para Revisão
"Analise este log de operações e identifique se as saídas ocorreram por falta de convicção (anatomia do candle) ou se fomos atingidos por um Liquidity Sweep antes do movimento real."
"Ajuste o script de indicadores para calcular a zona de 'Alternate Fibonacci Extension' para o segundo alvo (161.8%) em tendências fortes identificadas pelo ADX acima de 25

iblioteca CCXT (GitHub): A principal ferramenta de integração usada pelo robô para conectar-se a múltiplas exchanges de forma padronizada
. Ela é vital para o pipeline de dados OHLCV e execução de ordens
.
Link: https://github.com/ccxt/ccxt
Microservices Trading Platform (GitHub): Um repositório de código aberto que serviu de referência para a construção de uma infraestrutura de HFT (High-Frequency Trading) escalável, utilizando Node.js, Redis para cache de preços e validação de risco via gRPC
.
Link: https://github.com/CreateWithLevi/microservices-trading-platform
Documentação VectorBT: Fonte técnica sobre a biblioteca de backtesting vetorizado em Python, essencial para validar as estratégias de cruzamento de médias e indicadores de performance antes da execução em conta real
.
Link: https://vectorbt.dev/
