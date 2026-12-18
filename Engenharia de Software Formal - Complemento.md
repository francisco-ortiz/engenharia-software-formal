# Engenharia de Software Formal - Complemento
## 1. Uma abordagem integrada para a engenharia de software confiável

As tecnologias e os conceitos apresentados nas artigo anterior possui objetivo distinto, mas podem ser relacionados dentro de uma estratégia comum de engenharia de software. Essa relação não significa que todas as ferramentas devam ser utilizadas simultaneamente ou que exista uma integração automática entre elas. Significa que diferentes práticas podem atuar sobre aspectos complementares de um mesmo problema: especificar o comportamento esperado, implementar as regras de negócio, verificar propriedades, testar cenários de execução e preservar evidências de qualidade ao longo do ciclo de desenvolvimento.

A proposta é organizar essas práticas em torno de um princípio: **a confiabilidade do software deve ser tratada como uma propriedade construída e avaliada continuamente, e não como uma característica presumida após a implementação.**

Essa perspectiva aproxima cinco dimensões:

1. **Especificação:** transformar requisitos e regras de negócio em propriedades explícitas.
    
2. **Implementação:** construir componentes que respeitem as especificações, com responsabilidades e dependências bem delimitadas.
    
3. **Verificação:** demonstrar, dentro das hipóteses e dos limites dos modelos utilizados, que determinadas propriedades são satisfeitas.
    
4. **Validação:** executar testes para avaliar o comportamento do sistema em cenários concretos e gerados.
    
5. **Governança técnica:** manter rastreabilidade entre requisitos, contratos, código, testes, resultados de verificação e versões entregues.
    

O Design by Contract estabelece uma ligação entre especificação e implementação. O JML permite expressar contratos comportamentais associados ao código Java, enquanto o OpenJML verifica a consistência entre as especificações e a implementação por meio de análise estática dedutiva ou verificação em tempo de execução. Essa distinção é importante: a verificação estática procura estabelecer propriedades para todas as execuções que atendam às hipóteses especificadas, enquanto a verificação dinâmica avalia as condições durante execuções instrumentadas. [A1][A2]

O Lean 4 amplia a discussão para a formalização de modelos matemáticos e provas de propriedades. Entretanto, uma demonstração em Lean não estabelece automaticamente que um programa Java correspondente possui o mesmo comportamento. Para isso, é necessário definir uma relação formal entre o modelo matemático e a implementação, além de demonstrar que a implementação preserva as propriedades do modelo.

A programação funcional, por sua vez, oferece recursos de organização e modelagem que podem facilitar a construção de componentes com comportamentos previsíveis. Imutabilidade, composição de funções, tipos algébricos e tratamento explícito de efeitos contribuem para reduzir estados implícitos e delimitar responsabilidades. Esses recursos são encontrados, com características próprias, em Scala e Clojure. Não constituem, isoladamente, uma prova formal de correção.

A arquitetura hexagonal e a separação Functional Core, Imperative Shell complementam essa organização ao separar regras de negócio de mecanismos externos, como bancos de dados, interfaces, serviços remotos e sistemas de mensageria. Essa separação facilita a implementação de testes isolados e reduz a dependência do domínio em relação à infraestrutura. [A3][A4]

Portanto, a proposta não é substituir uma disciplina por outra, mas estabelecer uma relação explícita entre elas.

## 2. Processo integrado: da regra de negócio à evidência de qualidade

Uma forma prática de aplicar essa abordagem é organizar o ciclo de engenharia em etapas relacionadas.

### 2.1. Levantamento e formalização dos requisitos

O processo começa com a identificação das regras de negócio, das condições operacionais e das propriedades que precisam ser preservadas.

Um requisito como "uma transferência não pode gerar saldo negativo" precisa ser transformado em uma condição verificável.

Entretanto, essa afirmação isolada é insuficiente. É necessário estabelecer:

- Qual saldo será considerado: disponível, contábil ou bloqueado.
    
- Qual é a unidade monetária.
    
- Como são tratados valores fracionários e arredondamentos.
    
- Quais condições autorizam a transferência.
    
- Como são tratadas contas encerradas ou bloqueadas.
    
- Como são identificadas solicitações repetidas.
    
- Quais garantias são exigidas quando ocorre uma falha durante a persistência.
    

A formalização precisa eliminar ambiguidades antes de transformar o requisito em contrato.

### 2.2. Especificação por contratos

Com as regras identificadas, são definidas as propriedades que devem ser respeitadas pelos componentes.

As principais categorias são:

- Pré-condições: condições que devem ser verdadeiras antes da operação.
    
- Pós-condições: propriedades que devem ser verdadeiras após a conclusão.
    
- Invariantes: condições que precisam permanecer verdadeiras nos estados válidos.
    
- Restrições de efeitos: delimitação do estado que pode ser alterado.
    
- Condições de terminação: propriedades que permitem demonstrar que uma operação termina, quando aplicável.
    

O JML permite associar essas propriedades a métodos e classes Java. O OpenJML pode então verificar se a implementação satisfaz os contratos especificados, dentro dos recursos suportados e das hipóteses utilizadas na análise.

Uma especificação excessivamente permissiva pode permitir comportamentos incorretos. Uma especificação excessivamente restritiva pode impedir comportamentos válidos. Por isso, a qualidade do contrato depende da qualidade do requisito e da análise de domínio.

### 2.3. Implementação orientada à separação de responsabilidades

A implementação deve separar o cálculo das regras de negócio dos efeitos externos.

O núcleo funcional deve concentrar operações determinísticas e regras que possam ser avaliadas independentemente de banco de dados, rede ou interface.

A camada externa deve concentrar:

- Persistência.
    
- Controle transacional.
    
- Comunicação com serviços.
    
- Autenticação e autorização.
    
- Mensageria.
    
- Integrações com sistemas externos.
    

Essa separação permite que as regras de negócio sejam testadas e verificadas sem exigir a execução de toda a infraestrutura.

Na arquitetura hexagonal, as portas definem as interações necessárias e os adaptadores implementam a comunicação com tecnologias externas. O domínio não precisa conhecer os detalhes do banco de dados ou do protocolo utilizado para receber uma solicitação. [A3]

### 2.4. Verificação formal e testes

A implementação passa por mecanismos complementares de avaliação.

|Mecanismo|Objetivo|Evidência produzida|
|---|---|---|
|Análise estática convencional|Identificar problemas estruturais, padrões suspeitos e possíveis defeitos|Relatórios de análise|
|OpenJML / ESC|Verificar obrigações de prova derivadas dos contratos JML|Resultado da verificação das propriedades especificadas|
|OpenJML / RAC|Avaliar contratos durante a execução instrumentada|Resultado das verificações em tempo de execução|
|JUnit|Verificar comportamentos em cenários de teste definidos|Resultados dos testes|
|jqwik|Gerar entradas para tentar falsificar propriedades gerais|Casos executados e eventuais contraexemplos|
|Lean 4|Formalizar modelos e demonstrar teoremas|Provas verificadas pelo sistema|
|Xray|Organizar testes, evidências e rastreabilidade|Histórico e relacionamento dos testes com requisitos|

O teste baseado em propriedades merece atenção especial. Diferentemente de testes que utilizam apenas entradas escolhidas manualmente, ferramentas como jqwik geram conjuntos de entradas que atendem a determinadas pré-condições e procuram encontrar situações que falsifiquem a propriedade declarada. Isso amplia a exploração de cenários, mas não equivale a uma prova para todas as entradas possíveis. [A5]

A verificação formal também possui limites: uma prova demonstra uma propriedade em relação à especificação e às hipóteses consideradas. Ela não demonstra que a especificação representa corretamente a necessidade do negócio.

### 2.5. Integração contínua e rastreabilidade

A aplicação das práticas deve ser incorporada ao processo de integração contínua.

Uma execução de pipeline pode contemplar:

1. Compilação e validação estrutural.
    
2. Execução dos testes unitários.
    
3. Execução dos testes baseados em propriedades.
    
4. Verificação dos contratos JML.
    
5. Verificação dos modelos formais, quando houver relação com o componente avaliado.
    
6. Análise estática e de dependências.
    
7. Geração e armazenamento dos relatórios.
    
8. Associação dos resultados à versão do código e aos requisitos correspondentes.
    

Não é necessário que todos os componentes utilizem todas as ferramentas. A seleção deve considerar o risco, a criticidade e o custo de manutenção da especificação.

O resultado desejado é uma cadeia de evidências que permita responder:

- Qual requisito está sendo protegido?
    
- Qual contrato representa esse requisito?
    
- Qual componente implementa a regra?
    
- Quais propriedades foram verificadas?
    
- Quais cenários foram testados?
    
- Qual versão foi avaliada?
    
- Quais resultados foram obtidos?
    

Essa rastreabilidade é especialmente importante em sistemas que exigem auditoria, manutenção prolongada ou demonstração de conformidade.

## 3. Estudo de caso integrado: transferência entre contas

Para demonstrar como essas disciplinas podem trabalhar em conjunto, considere uma operação de transferência financeira entre duas contas de uma mesma moeda.

O exemplo é intencionalmente delimitado. Seu objetivo é demonstrar a integração conceitual entre requisitos, contratos, programação funcional, verificação formal, testes e arquitetura. Não representa uma implementação bancária completa nem uma prova de segurança transacional distribuída.

### 3.1. Regras de negócio

Considere as seguintes regras:

1. A conta de origem e a conta de destino devem existir.
    
2. As contas devem ser distintas.
    
3. O valor da transferência deve ser positivo.
    
4. A conta de origem deve possuir saldo suficiente.
    
5. A operação deve preservar o valor total entre as duas contas.
    
6. A operação não pode alterar informações alheias à transferência.
    
7. Uma transferência confirmada deve produzir os lançamentos correspondentes de débito e crédito.
    

As primeiras seis regras podem ser representadas por propriedades do domínio. A sétima exige considerar também a persistência e a conclusão da operação.

É importante não confundir a conservação matemática dos saldos com a garantia de que uma transação distribuída será executada atomicamente. São propriedades de níveis diferentes.

### 3.2. Modelo matemático

Sejam:

- ($S_o$): saldo inicial da conta de origem.
    
- ($S_d$): saldo inicial da conta de destino.
    
- ($V$): valor da transferência.
    
- ($S'_o$): saldo final da conta de origem.
    
- ($S'_d$): saldo final da conta de destino.
    

As condições básicas são:

$$  
V > 0  
$$

$$
S_o \geq V  
$$

Os saldos resultantes devem obedecer a:

$$
S'_o = S_o - V  
$$

$$
S'_d = S_d + V  
$$

A propriedade de conservação é:

$$
S'_o + S'_d = S_o + S_d  
$$

Essas expressões definem propriedades matemáticas do modelo. Elas não tratam, por si só, de autorização, concorrência, persistência, duplicidade de requisições ou falhas de comunicação.

Para valores monetários reais, também é necessário definir a política de precisão e escala da moeda. Em Java, `BigDecimal` oferece representação decimal de precisão arbitrária e controle explícito de arredondamento. A política de escala, arredondamento e conversão deve fazer parte do modelo de domínio, e não ficar implícita em operações aritméticas. [A6]

### 3.3. Contrato comportamental

Uma abordagem é isolar o cálculo da transferência em uma operação determinística que recebe os saldos e o valor, produzindo um resultado imutável.

Um contrato JML ilustrativo pode ser estruturado da seguinte maneira:

```
public record TransferResult(
    BigDecimal sourceBalance,
    BigDecimal targetBalance
) {}

public class TransferCalculator {

    /*@ public normal_behavior
      @   requires sourceBalance != null;
      @   requires targetBalance != null;
      @   requires amount != null;
      @   requires sourceBalance.signum() >= 0;
      @   requires targetBalance.signum() >= 0;
      @   requires amount.signum() > 0;
      @   requires sourceBalance.compareTo(amount) >= 0;
      @   assignable \nothing;
      @   ensures \result != null;
      @   ensures \result.sourceBalance().compareTo(
      @       sourceBalance.subtract(amount)) == 0;
      @   ensures \result.targetBalance().compareTo(
      @       targetBalance.add(amount)) == 0;
      @   ensures \result.sourceBalance().add(
      @       \result.targetBalance()).compareTo(
      @       sourceBalance.add(targetBalance)) == 0;
      @*/
    public static TransferResult calculate(
        BigDecimal sourceBalance,
        BigDecimal targetBalance,
        BigDecimal amount
    ) {
        return new TransferResult(
            sourceBalance.subtract(amount),
            targetBalance.add(amount)
        );
    }
}
```

O contrato expressa as condições de entrada, a ausência de efeitos colaterais no cálculo e as propriedades do resultado.

**Observação de implementação:** o trecho é um exemplo de estruturação de contrato, não um resultado de compilação ou prova já homologado. A sintaxe e a disponibilidade de especificações para métodos de `BigDecimal` e para os acessores do `record` precisam ser verificadas na versão de Java, JML e OpenJML escolhida. A demonstração depende também de o verificador possuir modelos adequados das operações utilizadas.

Se a ferramenta não conseguir estabelecer as propriedades diretamente sobre `BigDecimal`, pode ser necessário introduzir uma representação matemática de valores monetários em unidades mínimas inteiras, ou fornecer especificações auxiliares adequadas. A equivalência entre essa representação e a implementação decimal precisa ser explicitada.

O ponto principal é que o cálculo de domínio pode ser isolado e ter seu comportamento especificado sem depender de infraestrutura.

### 3.4. Relação com programação funcional

O exemplo utiliza um resultado imutável: em vez de alterar diretamente os objetos das contas, o cálculo produz novos valores.

Essa abordagem reduz efeitos colaterais e facilita a avaliação das propriedades.

Em Scala, uma modelagem equivalente pode utilizar `case class`, valores imutáveis e tipos que representem explicitamente sucesso ou falha. Em Clojure, estruturas persistentes e funções puras podem cumprir papel semelhante.

A escolha entre Java, Scala e Clojure depende do contexto de implementação, da experiência da equipe, das bibliotecas disponíveis e dos requisitos operacionais. Não existe necessidade de introduzir as três linguagens no mesmo sistema.

O benefício arquitetural está na separação entre o cálculo da regra de negócio e a execução dos efeitos externos.

### 3.5. Relação com Lean 4

O modelo matemático da transferência pode ser formalizado separadamente em Lean 4.

Por exemplo, pode-se demonstrar que, para valores inteiros não negativos e uma transferência válida, a soma dos saldos permanece constante.

A propriedade central é:

$$  
(S_o - V) + (S_d + V) = S_o + S_d  
$$

A demonstração em Lean estabelece a propriedade para o modelo formalizado.

Entretanto, isso não prova automaticamente que o método Java implementa o mesmo modelo. Para estabelecer essa relação, é necessário:

1. Definir a representação matemática dos valores monetários.
    
2. Definir como os valores Java são convertidos para essa representação.
    
3. Demonstrar que as operações implementadas preservam a relação entre os dois modelos.
    
4. Considerar as condições de overflow, precisão, escala e arredondamento aplicáveis.
    
5. Verificar a implementação Java com contratos compatíveis com as propriedades demonstradas.
    

Essa distinção evita uma conclusão incorreta bastante comum: uma prova matemática de um algoritmo não constitui, por si só, uma prova da implementação utilizada em produção.

### 3.6. Relação com testes

O mesmo conjunto de regras pode orientar testes unitários e testes baseados em propriedades.

Exemplos de propriedades a serem exercitadas:

- Uma transferência válida reduz o saldo de origem pelo valor transferido.
    
- O saldo de destino aumenta pelo mesmo valor.
    
- A soma dos saldos permanece constante.
    
- Uma transferência com valor zero deve ser rejeitada.
    
- Uma transferência com valor negativo deve ser rejeitada.
    
- Uma transferência superior ao saldo disponível deve ser rejeitada.
    
- Uma transferência entre a mesma conta deve ser rejeitada, conforme a regra de domínio adotada.
    

JUnit pode verificar cenários específicos e resultados esperados. jqwik pode gerar diferentes saldos e valores para tentar encontrar violações das propriedades.

Os testes devem incluir limites numéricos, valores mínimos, valores elevados, escalas decimais e condições de rejeição.

Os testes não substituem a verificação formal, e a verificação formal não substitui a validação dos requisitos. Ambos dependem da correção das propriedades escolhidas.

### 3.7. Relação com arquitetura hexagonal e transações

O cálculo anterior representa apenas o núcleo da regra de negócio.

Uma aplicação real precisa executar outras responsabilidades:

- Validar a identidade e a autorização do solicitante.
    
- Consultar as contas e seu estado operacional.
    
- Verificar a moeda e as restrições aplicáveis.
    
- Controlar a concorrência entre operações simultâneas.
    
- Persistir os lançamentos de débito e crédito.
    
- Registrar a identificação única da solicitação.
    
- Garantir tratamento adequado de falhas e repetições.
    
- Publicar eventos somente conforme a política de consistência adotada.
    

Uma organização possível seria:

```
Transferência
    |
    v
Application Service
    |
    +----> Validação de autorização
    |
    +----> Transfer Calculator
    |          |
    |          +----> Regras de domínio
    |          +----> Contratos JML
    |
    +----> Transaction Port
    |          |
    |          +----> Database Adapter
    |
    +----> Event Port
               |
               +----> Messaging Adapter
```

O serviço de aplicação coordena o caso de uso. O cálculo de domínio permanece independente da tecnologia de persistência.

A transação de banco de dados precisa garantir que os lançamentos correspondentes sejam persistidos de acordo com as propriedades de atomicidade exigidas. Em sistemas distribuídos, quando a operação atravessa serviços ou bancos independentes, podem ser necessárias estratégias como idempotência, outbox transacional, controle de concorrência e SAGA.

Essas garantias não decorrem automaticamente da prova do método `calculate`. Elas precisam ser modeladas e verificadas no nível correspondente.

Esse exemplo evidencia por que a separação arquitetural é relevante para a verificação: quanto mais delimitada a responsabilidade de um componente, mais precisa tende a ser a especificação de seu comportamento.

## 4. Responsabilidades e limites das disciplinas

A integração proposta exige preservar as diferenças entre os mecanismos envolvidos.

|Disciplina|O que oferece|O que não garante isoladamente|
|---|---|---|
|Design by Contract|Especificação explícita de comportamento|Correção dos requisitos especificados|
|OpenJML|Verificação de contratos em código Java|Correção de todo o sistema ou do ambiente de execução|
|Lean 4|Formalização e demonstração de propriedades matemáticas|Equivalência automática entre prova e implementação Java|
|Scala e Clojure|Recursos de programação funcional e modelagem|Ausência automática de defeitos|
|Functional Core, Imperative Shell|Separação entre regras e efeitos|Correção das regras de negócio|
|Arquitetura hexagonal|Isolamento entre domínio e adaptadores externos|Consistência distribuída automática|
|JUnit|Testes de cenários definidos|Cobertura de todos os estados possíveis|
|jqwik|Exploração de propriedades por geração de entradas|Demonstração matemática universal|
|Xray|Gestão e rastreabilidade de testes|Execução ou prova formal de propriedades|
|Agentes de IA|Apoio à análise, elaboração e automação|Correção ou validade das conclusões produzidas|

A matriz demonstra que não existe uma ferramenta que substitua todas as demais.

A estratégia deve combinar mecanismos de acordo com a natureza da propriedade, a criticidade do componente e o nível de evidência necessário.

## 5. Estratégia incremental de adoção e validação

A adoção de métodos formais em uma organização precisa considerar a capacidade técnica da equipe e o custo de manutenção das especificações.

Uma estratégia incremental evita tentar formalizar todo o sistema de uma só vez.

### Fase 1 — Identificação das regras críticas

Selecionar componentes que concentrem regras importantes, como:

- Cálculos financeiros.
    
- Controle de limites e saldos.
    
- Regras de autorização.
    
- Cálculos de preços e encargos.
    
- Transições de estados.
    
- Processamento de informações sensíveis.
    

O objetivo é identificar propriedades cujo descumprimento tenha impacto significativo.

### Fase 2 — Contratos nos componentes selecionados

Introduzir pré-condições, pós-condições e invariantes nos componentes escolhidos.

Inicialmente, os contratos podem ser utilizados como documentação executável e submetidos a verificações progressivas.

É importante manter as especificações próximas da implementação e sob controle de versão.

### Fase 3 — Verificação e testes complementares

Aplicar OpenJML nos componentes Java compatíveis com a ferramenta.

Utilizar JUnit para cenários específicos e jqwik para propriedades que possam ser exercitadas por geração de entradas.

Lean 4 pode ser introduzido quando existir necessidade de formalizar modelos matemáticos ou demonstrar propriedades que justifiquem o investimento adicional.

### Fase 4 — Integração com arquitetura e infraestrutura

Delimitar o núcleo de domínio, as portas e os adaptadores.

As regras críticas devem permanecer independentes de mecanismos externos sempre que isso for tecnicamente viável.

A persistência, a concorrência e as integrações distribuídas devem possuir especificações e estratégias de validação próprias.

### Fase 5 — Automação e evidências

Integrar as verificações e os testes ao pipeline de CI/CD.

Cada execução deve registrar:

- Identificação da versão do código.
    
- Versões das ferramentas utilizadas.
    
- Especificações avaliadas.
    
- Resultado das verificações.
    
- Testes executados.
    
- Falhas e contraexemplos encontrados.
    
- Exceções justificadas.
    
- Evidências associadas aos requisitos.
    

A equipe deve conseguir reproduzir os resultados sem depender de configurações individuais de desenvolvimento.

### Critérios de avaliação da adoção

A efetividade da abordagem pode ser acompanhada por indicadores como:

|Indicador|O que permite avaliar|
|---|---|
|Requisitos críticos formalizados|Quanto das regras relevantes possui especificação explícita|
|Contratos verificados|Quantas propriedades foram efetivamente submetidas à verificação|
|Obrigações de prova não resolvidas|Onde permanecem limitações ou dificuldades de verificação|
|Propriedades testadas|Quais regras são exercitadas por testes baseados em propriedades|
|Defeitos encontrados antes da entrega|Capacidade de antecipar problemas|
|Tempo de execução do pipeline|Custo operacional das verificações|
|Rastreabilidade dos requisitos|Capacidade de relacionar requisitos, código e evidências|
|Custo de manutenção dos contratos|Esforço necessário para preservar as especificações ao longo da evolução|

Esses indicadores não devem ser tratados isoladamente. Um percentual elevado de contratos não significa necessariamente maior confiabilidade se as propriedades especificadas forem irrelevantes ou incompletas.

O objetivo é avaliar a qualidade das evidências e o impacto efetivo das práticas sobre o desenvolvimento.

## 6. Inteligência artificial como apoio transversal à engenharia formal

A inteligência artificial pode atuar em diferentes etapas do processo, mas sua participação precisa ser delimitada.

Um agente de IA pode auxiliar na interpretação de requisitos, sugerir contratos JML, produzir casos de teste, identificar inconsistências aparentes e interpretar mensagens de erro dos verificadores.

Também pode auxiliar na manutenção de documentação e na análise de diferenças entre versões de especificações.

Entretanto, a geração de um contrato não significa que ele esteja correto. Um contrato pode ser sintaticamente válido e, ainda assim, representar incorretamente a regra de negócio.

Uma estratégia adequada é separar as responsabilidades:

|Atividade|Participação da IA|Responsável pela validação|
|---|---|---|
|Análise inicial de requisitos|Identificação de ambiguidades e sugestões|Analista e responsável pelo domínio|
|Elaboração de contratos|Proposição de pré-condições, pós-condições e invariantes|Engenheiro responsável pela especificação|
|Implementação|Sugestão de código e refatorações|Desenvolvedor|
|Geração de testes|Proposição de cenários e propriedades|Engenheiro de qualidade e desenvolvedor|
|Verificação formal|Preparação e execução assistida|Ferramenta de verificação e responsável técnico|
|Análise de falhas|Interpretação de relatórios e hipóteses de correção|Engenheiro responsável pela investigação|
|Aprovação de entrega|Organização das evidências|Responsáveis pelo processo de qualidade|

A evidência de verificação deve vir da execução efetiva das ferramentas e não da afirmação de um modelo de linguagem de que determinado código está correto.

Essa abordagem está alinhada à necessidade de governança, avaliação e gerenciamento de riscos ao longo do ciclo de vida de sistemas de IA, tema tratado pelo NIST no AI Risk Management Framework e em seu perfil específico para IA generativa. [A7]

A IA deve, portanto, ser considerada um recurso de produtividade e apoio à engenharia, não uma autoridade independente sobre a validade matemática ou funcional de uma implementação.

## 7. Natureza e contribuição da abordagem proposta

A contribuição desta abordagem está na integração conceitual e operacional de disciplinas que frequentemente são apresentadas de forma independente.

OpenJML, Lean 4, Scala, Clojure, JUnit, jqwik e ferramentas de gestão de testes não foram concebidos para representar uma única metodologia integrada. Cada tecnologia possui objetivos, fundamentos e limitações próprios.

A proposta consiste em organizar seu uso em torno de um processo de engenharia no qual:

1. Requisitos são transformados em propriedades explícitas.
    
2. Contratos representam o comportamento esperado dos componentes.
    
3. A implementação mantém separação entre regras de negócio e efeitos externos.
    
4. Métodos formais são aplicados às propriedades que justificam esse rigor.
    
5. Testes complementam a análise com cenários concretos e gerados.
    
6. A arquitetura delimita responsabilidades e facilita a verificação.
    
7. A integração contínua preserva evidências reproduzíveis.
    
8. Agentes de IA auxiliam atividades do processo, sob validação técnica.
    

Essa organização permite discutir a confiabilidade como uma responsabilidade distribuída entre especificação, implementação, verificação, validação e governança.

É importante delimitar a natureza da contribuição: não se propõe uma nova linguagem formal, um novo algoritmo de prova ou um substituto para arquiteturas existentes. Trata-se de uma síntese técnica orientada à aplicação, que relaciona fundamentos consolidados e propõe uma forma de incorporá-los ao ciclo de engenharia de software.

### Avaliação e evolução pela comunidade técnica

A validade prática dessa abordagem deve ser examinada por meio de exemplos reproduzíveis, discussão técnica e aplicação em problemas reais.

Uma publicação no GitHub pode evoluir além do texto inicial mediante:

- Disponibilização dos exemplos de código e contratos.
    
- Identificação das versões de Java, OpenJML, Lean e bibliotecas utilizadas.
    
- Inclusão dos comandos necessários para reproduzir as verificações.
    
- Apresentação dos resultados efetivamente obtidos.
    
- Registro de limitações, falhas e contraexemplos.
    
- Discussão de alternativas arquiteturais.
    
- Revisão das propostas a partir de contribuições técnicas da comunidade.
    

A avaliação deve considerar não apenas a aceitação do tema, mas a capacidade de outros profissionais reproduzirem os exemplos, identificarem limitações, contestarem decisões e aplicarem os conceitos em contextos diferentes.

O resultado esperado é um material técnico evolutivo, no qual a discussão conceitual seja acompanhada por evidências práticas.

A principal contribuição está em estabelecer uma perspectiva de engenharia na qual **especificação, programação, verificação formal, testes, arquitetura e inteligência artificial deixam de ser assuntos isolados e passam a ser tratados como partes complementares de uma estratégia de construção de software confiável.**

### Referências complementares

**[A1] OpenJML Project.** _About OpenJML — Java Modeling Language and Program Verification._  
Disponível em: [https://www.openjml.org/about/](https://www.openjml.org/about/)

**[A2] OpenJML Project.** _JML Tutorial — Introduction to Deductive Verification._  
Disponível em: [https://www.openjml.org/tutorial/Introduction](https://www.openjml.org/tutorial/Introduction)

**[A3] COCKBURN, Alistair.** _Hexagonal Architecture (Ports and Adapters)._ HaT Technical Report 2005.02, 2005.  
Disponível em: [https://alistair.cockburn.us/hexagonal-architecture/](https://alistair.cockburn.us/hexagonal-architecture/)

**[A4] Clojure Documentation.** _Data Structures; Refs and Transactions._  
Disponível em:

- [https://clojure.org/reference/data_structures](https://clojure.org/reference/data_structures)
    
- [https://clojure.org/reference/refs](https://clojure.org/reference/refs)
    

**[A5] jqwik Project.** _jqwik User Guide — Property-Based Testing for Java._  
Disponível em: [https://jqwik.net/docs/current/user-guide](https://jqwik.net/docs/current/user-guide)

**[A6] Oracle.** _Java Platform, Standard Edition — BigDecimal API Documentation._  
Disponível em: [https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/math/BigDecimal.html](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/math/BigDecimal.html)

**[A7] AUTIO, Chloe et al.** _Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile._ NIST AI 600-1, National Institute of Standards and Technology, 2024.  
DOI: [https://doi.org/10.6028/NIST.AI.600-1](https://doi.org/10.6028/NIST.AI.600-1)  
Disponível em: [https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)

**Referências adicionais para as tecnologias utilizadas no estudo de caso:**

**[A8] de MOURA, Leonardo; ULLRICH, Sebastian.** _The Lean 4 Theorem Prover and Programming Language._ CADE 28, 2021.  
DOI: [https://doi.org/10.1007/978-3-030-79876-5_37](https://doi.org/10.1007/978-3-030-79876-5_37)

**[A9] Scala Documentation.** _Why Scala 3? — Language Design and Functional Programming._  
Disponível em: [https://docs.scala-lang.org/scala3/book/why-scala-3.html](https://docs.scala-lang.org/scala3/book/why-scala-3.html)

**[A10] JUnit Team.** _JUnit 5 User Guide._  
Disponível em: [https://docs.junit.org/current/user-guide/](https://docs.junit.org/current/user-guide/)

**[A11] Oracle.** _Java Platform, Standard Edition — java.math Package._  
Disponível em: [https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/math/package-summary.html](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/math/package-summary.html)
