
# Engenharia de Software Formal: Programação Funcional, Verificação Matemática e Inteligência Artificial

## Uma abordagem integrada com Java, OpenJML, JML, Lean 4, Scala e Clojure

**Área:** Engenharia de Software, Arquitetura de Software, Métodos Formais e Inteligência Artificial  
**Foco:** Confiabilidade, especificação formal, verificação de algoritmos e desenvolvimento assistido por IA.

---

## Resumo

A evolução da Engenharia de Software exige abordagens que ultrapassem a implementação de funcionalidades e a identificação de defeitos por meio de testes convencionais. Em sistemas de maior criticidade, é necessário estabelecer propriedades verificáveis, definir formalmente os comportamentos esperados e demonstrar que determinadas implementações respeitam suas especificações.

Este artigo apresenta uma abordagem integrada de Engenharia de Software Formal, explorando a relação entre programação funcional, Design by Contract, verificação dedutiva, demonstração de teoremas e inteligência artificial.

São analisadas as tecnologias Java, OpenJML, Java Modeling Language (JML), Lean 4, Scala e Clojure, considerando suas características, diferenças conceituais e possibilidades de aplicação em arquiteturas de software corporativas.

A discussão utiliza como referência um algoritmo de busca binária, inicialmente especificado por meio de contratos formais em Java, permitindo compreender a relação entre pré-condições, pós-condições, invariantes, imutabilidade, terminação e demonstração de propriedades.

Também são examinadas a integração dessas práticas ao ciclo de desenvolvimento, a relação com testes automatizados e ferramentas de gestão de qualidade, como JUnit e Xray, além da possibilidade de incorporar agentes de inteligência artificial ao processo de especificação, implementação e verificação.

O objetivo é apresentar uma estratégia de engenharia na qual os requisitos possam ser transformados em propriedades explícitas, as implementações sejam verificadas em relação a essas propriedades e os resultados sejam integrados aos processos de qualidade e entrega de software.

**Palavras-chave:** Engenharia de Software Formal; OpenJML; JML; Lean 4; Scala; Clojure; Programação Funcional; Design by Contract; Formal Verification; AI Agent Engineering.

---

# 1. Introdução

O desenvolvimento tradicional de software é fortemente baseado na implementação de requisitos, na execução de testes e na correção de defeitos identificados durante o ciclo de desenvolvimento.

Essa abordagem continua sendo indispensável, mas apresenta uma limitação fundamental: os testes verificam comportamentos para determinados cenários, enquanto a quantidade de estados e combinações possíveis de um sistema pode ser significativamente maior do que os cenários executados.

Em sistemas financeiros, hospitalares, industriais, de controle e processamento distribuído, determinados comportamentos não podem depender exclusivamente da cobertura de testes.

Considere algumas propriedades:

- Uma transferência bancária não pode produzir um saldo negativo quando essa condição é proibida pelo domínio.
    
- Uma operação de processamento financeiro não pode contabilizar o mesmo evento duas vezes.
    
- Um algoritmo de busca precisa retornar um resultado válido ou demonstrar que o elemento não existe.
    
- Uma operação de estoque não pode produzir quantidades inconsistentes.
    
- Uma transação precisa preservar as regras de integridade mesmo diante de falhas intermediárias.
    

Esses requisitos podem ser tratados como propriedades formais do sistema.

A Engenharia de Software Formal propõe justamente essa mudança de perspectiva: em vez de apenas verificar se determinados exemplos funcionam, especificar matematicamente o comportamento esperado e utilizar mecanismos de verificação para demonstrar que a implementação respeita essas especificações.

Isso não significa abandonar testes automatizados, linguagens convencionais ou arquiteturas corporativas. Significa acrescentar uma camada de rigor ao desenvolvimento.

## 1.1. Da implementação à demonstração de propriedades

É importante distinguir três atividades:

|Atividade|Objetivo|Pergunta respondida|
|---|---|---|
|Desenvolvimento|Implementar funcionalidades|Como o sistema executa a operação?|
|Testes|Verificar comportamentos observáveis|O sistema funciona nos cenários testados?|
|Verificação formal|Demonstrar propriedades especificadas|A implementação satisfaz as propriedades estabelecidas sob as hipóteses consideradas?|

Essas atividades são complementares.

A verificação formal não demonstra automaticamente que os requisitos representam corretamente a necessidade do negócio. Ela demonstra propriedades da implementação em relação às especificações fornecidas.

Consequentemente, a qualidade das especificações é tão importante quanto a qualidade do código.

---

# 2. Fundamentos da Engenharia de Software Formal

A verificação formal utiliza fundamentos matemáticos e lógicos para especificar e analisar o comportamento de programas.

Entre as principais abordagens estão:

- Design by Contract.
    
- Deductive Verification.
    
- Model Checking.
    
- Theorem Proving.
    
- Type Theory.
    
- Program Logic.
    
- Formal Specification.
    

Embora relacionadas, essas abordagens não são equivalentes.

Neste trabalho, o foco está principalmente em contratos formais, verificação dedutiva e demonstração de propriedades matemáticas.

## 2.1. Design by Contract

Design by Contract (DbC), ou Projeto por Contrato, estabelece que uma operação deve declarar formalmente as condições necessárias para sua execução e os resultados que se compromete a produzir.

Um contrato possui três elementos fundamentais.

### Pré-condições

Condições que precisam ser verdadeiras antes da execução de uma operação.

Representam as responsabilidades do chamador.

Exemplo:

- A conta precisa existir.
    
- O valor da transferência deve ser positivo.
    
- O array utilizado em uma busca não pode ser nulo.
    

### Pós-condições

Condições que precisam ser verdadeiras após a execução bem-sucedida.

Representam as garantias oferecidas pela operação.

Exemplo:

- O saldo final corresponde ao saldo anterior menos o valor transferido.
    
- O índice retornado corresponde ao elemento procurado.
    
- O processamento não altera dados fora do escopo permitido.
    

### Invariantes

Propriedades que precisam permanecer verdadeiras durante os estados válidos de um objeto ou estrutura.

Exemplo:

- O saldo de uma conta não pode ser negativo.
    
- Uma quantidade em estoque não pode ser inferior ao limite permitido.
    
- Uma estrutura de dados precisa preservar suas propriedades de ordenação.
    

Formalmente, podemos representar um contrato como:

$$  
{P}\ C\ {Q}  
$$

Onde:

- $P$ representa a pré-condição.
    
- $C$ representa o comando ou operação.
    
- $Q$ representa a pós-condição.
    

A interpretação é: se a operação começar em um estado que satisfaça $P$, sua execução deverá respeitar as garantias expressas por $Q$, considerando também as condições de terminação e os efeitos especificados.

## 2.2. Verificação dedutiva

A verificação dedutiva utiliza regras lógicas para demonstrar que a implementação satisfaz seu contrato.

Diferentemente dos testes, não depende de executar uma coleção de entradas concretas.

O processo constrói obrigações de prova a partir do código e das especificações.

Essas obrigações podem ser encaminhadas a solvers SMT (_Satisfiability Modulo Theories_), que verificam a validade das condições lógicas geradas.

É importante observar que uma ferramenta de verificação dedutiva pode não conseguir demonstrar uma propriedade mesmo quando a implementação está correta. Isso pode ocorrer por limitações do solver, da modelagem ou da capacidade de automação da prova.

Uma propriedade não demonstrada não deve ser confundida com uma propriedade comprovadamente falsa.

---

# 3. OpenJML e Java Modeling Language

## 3.1. O que é JML?

Java Modeling Language (JML) é uma linguagem de especificação comportamental para programas Java.

Ela permite expressar contratos diretamente no código, utilizando comentários estruturados e expressões com sintaxe semelhante à linguagem Java.

Entre suas principais construções estão:

|Construção|Finalidade|
|---|---|
|`requires`|Definir pré-condições.|
|`ensures`|Definir pós-condições.|
|`invariant`|Definir invariantes.|
|`assignable`|Definir os locais que podem ser modificados.|
|`\result`|Referenciar o resultado da operação.|
|`\old`|Referenciar o estado anterior à execução.|
|`assert`|Declarar uma condição que deve ser demonstrável.|
|`measured_by`|Especificar uma medida de terminação de recursão.|

Exemplo:

```
public class ContaBancaria {

    private int saldo;

    /*@
      @ requires valor > 0;
      @ ensures saldo == \old(saldo) + valor;
      @*/
    public void depositar(int valor) {
        saldo += valor;
    }
}
```

A implementação continua sendo Java. A especificação JML acrescenta informações sobre o comportamento esperado.

## 3.2. O que é OpenJML?

OpenJML é uma suíte de ferramentas para analisar, verificar e executar verificações de contratos JML em programas Java.

Suas funcionalidades incluem:

- Análise sintática e verificação de tipos das especificações.
    
- Verificação estática dedutiva.
    
- Verificação de asserções em tempo de execução.
    
- Integração com ambientes de desenvolvimento.
    
- Encaminhamento de obrigações de prova para solvers SMT.
    

Uma distinção técnica importante: OpenJML não é, por si só, um solver SMT ou um assistente de provas matemáticas independente.

Ele traduz as especificações e o código para obrigações de prova, encaminhando-as aos mecanismos de verificação apropriados.

Existem duas modalidades relevantes:

**ESC — Extended Static Checking**

Realiza verificação estática sem executar o programa, utilizando raciocínio simbólico e obrigações de prova.

**RAC — Runtime Assertion Checking**

Permite verificar asserções e contratos durante a execução de um programa instrumentado.

A verificação estática pode oferecer garantias mais abrangentes do que a execução de cenários específicos, desde que as hipóteses, os contratos e os limites da análise sejam respeitados.

---

# 4. Estudo de caso: busca binária com especificação formal

A busca binária é um exemplo adequado para compreender a diferença entre implementar um algoritmo e especificar formalmente suas propriedades.

Considere um array ordenado de inteiros.

O algoritmo deve:

1. Receber um array e um valor procurado.
    
2. Retornar um índice válido quando encontrar o elemento.
    
3. Retornar `-1` quando o elemento não existir.
    
4. Não modificar o array.
    
5. Respeitar os limites do intervalo de busca.
    
6. Terminar sua execução.
    

## 4.1. Implementação Java com contratos JML

A especificação abaixo amplia o exemplo inicial, incluindo uma propriedade fundamental que não pode ser omitida: a ordenação do array.

```
public class BuscaBinariaVerificada {

    /*@
      @ public normal_behavior
      @ requires arr != null;
      @ requires (\forall int i;
      @     0 <= i && i < arr.length - 1;
      @     arr[i] <= arr[i + 1]);
      @ assignable \nothing;
      @ ensures (\result == -1) <==>
      @     !(\exists int i;
      @         0 <= i && i < arr.length;
      @         arr[i] == alvo);
      @ ensures \result != -1 ==>
      @     0 <= \result &&
      @     \result < arr.length &&
      @     arr[\result] == alvo;
      @*/
    public static int buscaBinaria(int[] arr, int alvo) {

        return aux(arr, alvo, 0, arr.length);
    }

    /*@
      @ requires arr != null;
      @ requires (\forall int i;
      @     0 <= i && i < arr.length - 1;
      @     arr[i] <= arr[i + 1]);
      @ requires 0 <= lo && lo <= hi;
      @ requires hi <= arr.length;
      @ assignable \nothing;
      @ measured_by (\bigint)hi - lo;
      @ ensures (\result == -1) <==>
      @     !(\exists int i;
      @         lo <= i && i < hi;
      @         arr[i] == alvo);
      @ ensures \result != -1 ==>
      @     lo <= \result &&
      @     \result < hi &&
      @     arr[\result] == alvo;
      @*/
    private static int aux(
            int[] arr,
            int alvo,
            int lo,
            int hi) {

        if (lo < hi) {

            int mid = lo + (hi - lo) / 2;

            //@ assert 0 <= mid && mid < arr.length;

            int val = arr[mid];

            if (val == alvo) {
                return mid;

            } else if (val < alvo) {

                return aux(arr, alvo, mid + 1, hi);

            } else {

                return aux(arr, alvo, lo, mid);
            }
        }

        return -1;
    }

    public static void main(String[] args) {

        int[] numeros = {1, 3, 5, 7, 9, 11};

        System.out.println(
            buscaBinaria(numeros, 7)
        );

        System.out.println(
            buscaBinaria(numeros, 4)
        );
    }
}
```

O código apresenta propriedades que vão além da verificação de resultados específicos.

### 4.1.1. Ordenação como pré-condição

A expressão:

```
//@ requires (\forall int i;
//@     0 <= i && i < arr.length - 1;
//@     arr[i] <= arr[i + 1]);
```

Estabelece que todos os elementos consecutivos estão ordenados em ordem crescente ou permanecem iguais.

Essa condição é essencial porque a busca binária depende da propriedade de ordenação para eliminar partes do intervalo.

Sem essa pré-condição, não existe justificativa matemática para descartar metade do array.

### 4.1.2. Preservação do estado

A declaração:

```
//@ assignable \nothing;
```

Especifica que a operação não pode modificar locais do estado previamente existente.

Isso é particularmente importante em operações de consulta, nas quais a alteração acidental de dados não faz parte do comportamento esperado.

### 4.1.3. Pós-condição completa

A especificação utiliza:

```
//@ ensures (\result == -1) <==>
//@     !(\exists int i;
//@         0 <= i && i < arr.length;
//@         arr[i] == alvo);
```

Essa condição estabelece uma equivalência:

- Se o algoritmo retorna `-1`, o elemento não existe.
    
- Se o elemento não existe, o algoritmo retorna `-1`.
    

Também existe uma segunda pós-condição que garante que qualquer índice retornado seja válido e contenha o elemento procurado.

Essa distinção é fundamental.

Uma especificação que garante apenas que o índice retornado é válido não demonstra que o algoritmo encontra todos os elementos existentes.

### 4.1.4. Terminação da recursão

A expressão:

```
//@ measured_by (\bigint)hi - lo;
```

Define uma medida matemática de terminação.

A cada chamada recursiva, o intervalo deve diminuir estritamente:

$$  
0 \leq hi-lo  
$$

Quando o valor procurado está à direita:

$$  
hi-(mid+1)<hi-lo  
$$

Quando está à esquerda:

$$  
mid-lo<hi-lo  
$$

Como o intervalo é finito e a medida é um inteiro não negativo, a recursão não pode continuar indefinidamente se essas condições forem demonstradas.

O uso de `\bigint` evita que a medida matemática seja interpretada como uma operação sujeita ao overflow de `int`.

### 4.1.5. O papel das asserções

A declaração:

```
//@ assert 0 <= mid && mid < arr.length;
```

Explicita uma propriedade que precisa ser demonstrada pelo verificador.

Uma asserção não constitui uma prova por si só. Ela representa uma obrigação de prova que o OpenJML precisa satisfazer.

## 4.2. Limitações que precisam ser consideradas

O exemplo apresenta uma especificação mais completa, mas não se deve presumir que qualquer versão do OpenJML conseguirá demonstrar automaticamente todas as obrigações sem ajustes.

A verificação de expressões quantificadas, a modelagem de arrays e a capacidade dos solvers podem exigir assistência adicional.

Também é importante conhecer as limitações de implementação do OpenJML para diferentes construções de JML.

Em particular:

- O suporte a terminação recursiva é mais restrito que o suporte a contratos básicos.
    
- A complexidade das expressões quantificadas pode dificultar a prova.
    
- Uma propriedade pode exigir lemas auxiliares ou decomposição em obrigações menores.
    
- A aprovação de um contrato não garante que ele represente corretamente o requisito de negócio.
    

Portanto, o exemplo deve ser tratado como uma especificação a ser submetida ao OpenJML e validada com a versão e configuração utilizadas no projeto.

---

# 5. Lean 4: programação funcional e demonstração de teoremas

Lean ocupa uma posição diferente de OpenJML.

Enquanto OpenJML trabalha com especificações JML associadas a implementações Java, Lean permite expressar definições, propriedades e demonstrações matemáticas dentro de seu próprio sistema de tipos.

Lean 4 é baseado em teoria dos tipos dependentes (_Dependent Type Theory_).

Isso permite representar matematicamente propriedades de estruturas e algoritmos, construir demonstrações e verificar essas demonstrações por meio de um núcleo lógico de pequena dimensão.

## 5.1. O que significa provar um algoritmo?

Considere novamente a busca binária.

Podemos separar o problema em três elementos:

1. Definir matematicamente o domínio de entrada.
    
2. Definir o comportamento esperado do algoritmo.
    
3. Demonstrar que a implementação respeita esse comportamento.
    

Em Lean, uma propriedade pode ser expressa como um teorema:

```
theorem propriedade_exemplo
    (n : Nat) :
    n + 0 = n := by
  rfl
```

O exemplo é simples, mas demonstra a estrutura fundamental:

- Existe uma proposição matemática.
    
- Existe uma demonstração.
    
- O sistema verifica se a demonstração é válida.
    

Em problemas reais, as demonstrações podem envolver indução, invariantes, relações de ordem, recursão e propriedades de estruturas de dados.

## 5.2. Lean como linguagem funcional

Lean também é uma linguagem de programação funcional.

Seus recursos incluem:

- Funções recursivas.
    
- Tipos algébricos.
    
- Pattern matching.
    
- Tipos dependentes.
    
- Imutabilidade como abordagem natural de modelagem.
    
- Demonstrações incorporadas ao sistema de tipos.
    

Um aspecto importante é que Lean permite utilizar a mesma linguagem para definir estruturas matemáticas, escrever programas e demonstrar propriedades sobre essas estruturas.

Isso cria uma relação muito forte entre programação funcional e verificação formal.

## 5.3. OpenJML e Lean são complementares?

Sim, mas é importante compreender que possuem objetivos e mecanismos diferentes.

|Aspecto|OpenJML|Lean 4|
|---|---|---|
|Linguagem|Java + JML|Lean|
|Abordagem|Verificação dedutiva de programas Java|Provas interativas e programação funcional|
|Especificação|Contratos associados à implementação|Proposições e tipos|
|Verificação|Obrigações de prova e solvers SMT|Núcleo de verificação de termos de prova|
|Integração com Java|Direta|Exige integração ou tradução|
|Principal aplicação|Verificar implementações Java|Demonstrar propriedades matemáticas e formalizar algoritmos|

Uma estratégia possível é utilizar Lean para formalizar propriedades matemáticas de um algoritmo e OpenJML para verificar uma implementação Java que deve respeitar um contrato correspondente.

Entretanto, existe uma etapa que não pode ser ignorada: estabelecer a correspondência entre a especificação matemática e o contrato JML.

A prova de uma propriedade em Lean não comprova automaticamente que uma implementação Java respeita essa propriedade.

Para estabelecer essa garantia, é necessário demonstrar a relação entre os modelos e a implementação.

---

# 6. Programação funcional: Scala e Clojure

A programação funcional está diretamente relacionada à construção de sistemas previsíveis, especialmente quando as regras de negócio podem ser expressas como transformações de valores.

Seu principal diferencial não é apenas uma sintaxe diferente, mas uma maneira de organizar o estado, os efeitos e as operações.

Entre os conceitos fundamentais estão:

- Imutabilidade.
    
- Funções puras.
    
- Transparência referencial.
    
- Funções de primeira classe.
    
- Composição funcional.
    
- Tratamento explícito de erros.
    
- Separação entre efeitos e lógica de negócio.
    

Essas características facilitam o raciocínio sobre o comportamento dos programas.

Entretanto, programação funcional não equivale a verificação formal.

Uma função pura pode produzir resultados incorretos. A imutabilidade não demonstra que um algoritmo satisfaz sua especificação.

Essas características apenas tornam determinadas propriedades mais fáceis de modelar, testar e verificar.

## 6.1. Scala: programação funcional com tipagem estática

Scala combina programação funcional e orientação a objetos em um sistema de tipos estático e expressivo.

Executada principalmente na JVM, permite integração com bibliotecas e aplicações Java.

Entre seus recursos relevantes estão:

|Recurso|Aplicação|
|---|---|
|`case class`|Modelagem de estruturas de domínio.|
|`Option`|Representação de valores opcionais.|
|`Either`|Representação explícita de sucesso ou falha.|
|`enum`|Modelagem de estados e alternativas.|
|`pattern matching`|Tratamento estruturado de diferentes estados.|
|`val`|Declaração de valores imutáveis.|
|Coleções imutáveis|Transformações sem alteração do estado original.|
|Funções de ordem superior|Composição e reutilização de operações.|

### Exemplo: modelagem de uma conta bancária

```
case class Conta(saldo: BigDecimal)

def depositar(
    conta: Conta,
    valor: BigDecimal
): Either[String, Conta] = {

  if (valor <= 0)
    Left("Valor inválido")
  else
    Right(
      conta.copy(
        saldo = conta.saldo + valor
      )
    )
}
```

A operação não modifica a conta original.

Ela recebe um valor e retorna um novo estado ou uma falha explicitamente representada.

Essa abordagem facilita:

- Testes determinísticos.
    
- Composição de operações.
    
- Controle de estados.
    
- Tratamento de erros.
    
- Modelagem de regras de negócio.
    

### Tipagem como mecanismo de restrição

O sistema de tipos de Scala permite representar estados e resultados de maneira mais explícita.

Por exemplo:

```
enum ResultadoTransferencia:
  case Aprovada(id: String)
  case SaldoInsuficiente
  case ContaInvalida
```

Em vez de utilizar códigos numéricos ou strings arbitrárias, o domínio define um conjunto conhecido de resultados.

Isso reduz determinadas classes de erros e torna o código mais expressivo.

## 6.2. Clojure: imutabilidade e estruturas persistentes

Clojure é um dialeto Lisp predominantemente funcional, executado na JVM e caracterizado pelo uso de estruturas de dados imutáveis e persistentes.

Uma estrutura persistente permite produzir uma nova versão dos dados sem destruir a versão anterior.

Isso é normalmente implementado por compartilhamento estrutural (_structural sharing_), evitando a necessidade de copiar integralmente todas as estruturas.

Exemplo:

```
(def conta {:saldo 1000})

(defn depositar [conta valor]
  (if (pos? valor)
    (update conta :saldo + valor)
    (throw
      (ex-info "Valor inválido"
               {:valor valor}))))

(def nova-conta
  (depositar conta 500))
```

Resultado:

```
conta
; {:saldo 1000}

nova-conta
; {:saldo 1500}
```

A estrutura original continua disponível.

### 6.2.1. Concorrência e Software Transactional Memory

Clojure possui mecanismos específicos para administrar estado concorrente.

Entre eles está o STM (_Software Transactional Memory_), implementado principalmente por meio de `Refs` e transações `dosync`.

Exemplo conceitual:

```
(def saldo (ref 1000))

(defn debitar [valor]
  (dosync
    (when (< @saldo valor)
      (throw
        (ex-info "Saldo insuficiente" {})))

    (alter saldo - valor)))
```

O STM permite coordenar alterações em referências compartilhadas dentro de transações, com garantias de atomicidade, consistência e isolamento.

Isso não substitui transações de banco de dados ou protocolos de consistência distribuída, mas oferece um mecanismo importante para administrar estado concorrente dentro do processo.

## 6.3. Scala e Clojure na Engenharia de Software Formal

As duas linguagens oferecem características favoráveis à modelagem de sistemas previsíveis.

A diferença está na abordagem.

Scala oferece tipagem estática expressiva, integração com orientação a objetos e restrições verificadas pelo compilador.

Clojure enfatiza estruturas persistentes, composição funcional e gerenciamento explícito de estado.

Lean vai além dessas características ao permitir que propriedades matemáticas sejam expressas como tipos e proposições acompanhadas de demonstrações verificáveis.

Portanto, podemos estabelecer a seguinte relação:

|Tecnologia|Contribuição|
|---|---|
|Scala|Modelagem funcional com tipagem estática.|
|Clojure|Transformações funcionais e controle de estado concorrente.|
|Lean|Formalização e demonstração de propriedades matemáticas.|
|OpenJML|Verificação de contratos em implementações Java.|

---

# 7. Functional Core, Imperative Shell

Um padrão arquitetural particularmente interessante para combinar programação funcional e sistemas corporativos é o **Functional Core, Imperative Shell**.

A proposta consiste em separar a lógica de negócio dos efeitos externos.

## 7.1. Functional Core

O núcleo funcional concentra:

- Regras de negócio.
    
- Cálculos.
    
- Transformações de dados.
    
- Validações.
    
- Decisões de domínio.
    
- Operações determinísticas.
    

Preferencialmente, utiliza funções puras e valores imutáveis.

## 7.2. Imperative Shell

A camada externa administra:

- Banco de dados.
    
- APIs.
    
- Mensageria.
    
- Arquivos.
    
- Comunicação com serviços externos.
    
- Transações.
    
- Logs.
    
- Infraestrutura.
    

Essa separação reduz o acoplamento entre regras de negócio e infraestrutura.

## 7.3. Relação com Clean Architecture e Hexagonal Architecture

Functional Core, Imperative Shell não substitui Clean Architecture ou Hexagonal Architecture.

São abordagens complementares.

Uma arquitetura hexagonal organiza a aplicação em torno de portas e adaptadores, isolando o domínio das tecnologias externas.

O Functional Core, Imperative Shell ajuda a organizar internamente as operações e os efeitos.

A combinação permite estabelecer contratos formais nas operações mais importantes do domínio.

Uma organização conceitual seria:

```
Application
│
├── Adapters
│   ├── REST API
│   ├── Messaging
│   └── User Interface
│
├── Domain
│   ├── Entities
│   ├── Value Objects
│   ├── Functional Core
│   ├── Business Rules
│   └── Formal Contracts
│
├── Application Services
│   ├── Use Cases
│   └── Transaction Coordination
│
└── Infrastructure
    ├── Database
    ├── External Services
    └── Messaging Infrastructure
```

A verificação formal atua como uma atividade transversal sobre os componentes selecionados.

Não é necessário transformar todos os módulos em programas matematicamente formalizados. A seleção deve considerar a criticidade e o custo da verificação.

---

# 8. Verificação formal, testes automatizados e Xray

Uma das questões mais importantes é compreender onde a verificação formal se encaixa no processo de qualidade.

OpenJML, Lean, JUnit e Xray não são ferramentas concorrentes.

Elas atendem a necessidades diferentes.

## 8.1. Testes unitários

JUnit permite executar testes automatizados sobre métodos e componentes.

Exemplo:

```
@Test
void deveEncontrarElemento() {

    int[] valores = {1, 3, 5, 7, 9};

    int resultado =
        BuscaBinariaVerificada
            .buscaBinaria(valores, 7);

    assertEquals(3, resultado);
}
```

Esse teste verifica um cenário específico.

Outros testes podem verificar elementos inexistentes, arrays vazios, limites e entradas especiais.

## 8.2. Property-Based Testing

O Property-Based Testing amplia a estratégia de testes por meio da geração de entradas e da verificação de propriedades.

Em vez de escrever apenas exemplos individuais, o desenvolvedor declara relações que devem ser verdadeiras para diferentes entradas.

Uma propriedade para busca binária poderia ser:

> Se o valor existe no array ordenado, o índice retornado deve estar dentro dos limites e apontar para o valor procurado.

Ferramentas como jqwik permitem aplicar essa abordagem no ecossistema Java.

Property-Based Testing continua sendo teste executável, não demonstração formal para todas as entradas possíveis.

Entretanto, é uma excelente complementação da verificação dedutiva.

## 8.3. Xray: gestão e rastreabilidade de testes

Xray é uma ferramenta de gestão do ciclo de testes integrada ao Jira.

Permite:

- Planejamento de testes.
    
- Organização de casos de teste.
    
- Execução manual e automatizada.
    
- Registro de resultados.
    
- Rastreabilidade entre requisitos e testes.
    
- Relatórios de cobertura.
    

Xray não é um provador formal e não executa demonstrações matemáticas por conta própria.

Sua contribuição está na organização e rastreabilidade dos resultados.

Uma integração pode registrar:

- Qual requisito originou determinada propriedade.
    
- Qual contrato foi implementado.
    
- Qual verificação foi executada.
    
- Qual versão do código foi analisada.
    
- Qual resultado foi produzido.
    
- Quais evidências estão associadas à execução.
    

## 8.4. Comparação das ferramentas

|Ferramenta|Responsabilidade|
|---|---|
|OpenJML|Verificar contratos de código Java.|
|Lean|Verificar demonstrações formais.|
|JUnit|Executar testes automatizados.|
|Mockito|Isolar dependências nos testes.|
|jqwik|Executar testes baseados em propriedades.|
|JaCoCo|Medir cobertura de testes.|
|SonarQube|Analisar qualidade e problemas estáticos.|
|Xray|Gerenciar testes, execuções e rastreabilidade.|

Nenhuma dessas ferramentas, isoladamente, garante a qualidade completa de um sistema.

A estratégia consiste em combinar os mecanismos de acordo com o risco, a criticidade e a natureza dos requisitos.

---

# 9. Integração ao ciclo de desenvolvimento e CI/CD

A verificação formal precisa fazer parte do processo de engenharia, e não ser uma atividade isolada executada ocasionalmente.

Uma possibilidade é incorporá-la ao pipeline de integração contínua.

## 9.1. Fluxo proposto

```
REQUISITOS
    |
    v
ESPECIFICAÇÃO FORMAL
    |
    v
IMPLEMENTAÇÃO
    |
    v
ANÁLISE ESTÁTICA
    |
    v
OPENJML / VERIFICAÇÃO FORMAL
    |
    v
TESTES UNITÁRIOS
    |
    v
PROPERTY-BASED TESTING
    |
    v
TESTES DE INTEGRAÇÃO
    |
    v
RASTREABILIDADE / XRAY
    |
    v
HOMOLOGAÇÃO
    |
    v
CI/CD
    |
    v
IMPLANTAÇÃO
```

Nem todas as etapas precisam ser sequenciais. Algumas verificações podem ser executadas em paralelo, desde que as dependências e os critérios de aprovação estejam definidos.

## 9.2. Critérios de aprovação

Um pipeline que incorpora verificação formal precisa diferenciar situações distintas:

|Resultado|Tratamento|
|---|---|
|Propriedade demonstrada|Registrar aprovação da obrigação de prova.|
|Propriedade violada|Registrar contraexemplo ou falha.|
|Propriedade não demonstrada|Exigir análise técnica.|
|Ferramenta indisponível|Registrar falha de infraestrutura.|
|Especificação inconsistente|Corrigir o contrato antes de aprovar.|

É importante não tratar a ausência de resultados como aprovação.

Da mesma forma, uma falha de prova não significa necessariamente que o algoritmo esteja incorreto.

Pode indicar que a especificação está incompleta ou que o mecanismo de prova precisa de assistência.

## 9.3. Artefatos de verificação

Para permitir rastreabilidade, cada execução pode registrar:

- Identificador do requisito.
    
- Identificador do contrato.
    
- Arquivo e método analisados.
    
- Commit e versão do código.
    
- Versão da ferramenta.
    
- Configuração do solver.
    
- Resultado da verificação.
    
- Mensagens de erro.
    
- Contraexemplos, quando disponíveis.
    
- Data e identificação da execução.
    

Esses registros permitem auditar a evolução das propriedades verificadas e identificar regressões.

---

# 10. Inteligência Artificial e agentes de Engenharia de Software

A incorporação de inteligência artificial amplia as possibilidades de automação do processo.

Entretanto, existe uma distinção fundamental entre gerar código e demonstrar sua correção.

Um modelo de linguagem pode gerar uma implementação aparentemente correta, mas isso não significa que tenha demonstrado formalmente suas propriedades.

A verificação precisa ser realizada por ferramentas apropriadas.

## 10.1. Agente de especificação

Responsável por analisar requisitos e propor contratos formais.

Exemplo:

Requisito:

> Uma transferência bancária não pode debitar um valor superior ao saldo disponível.

O agente pode propor:

- Pré-condição: valor positivo.
    
- Pré-condição: conta válida.
    
- Pré-condição: saldo suficiente.
    
- Pós-condição: saldo final igual ao saldo anterior menos o valor transferido.
    
- Invariante: saldo não negativo.
    

A especificação precisa ser revisada e validada em relação às regras reais do negócio.

## 10.2. Agente de implementação

Pode utilizar os contratos para produzir código Java, Scala ou Clojure.

Também pode:

- Sugerir estruturas de domínio.
    
- Identificar estados inválidos.
    
- Recomendar funções puras.
    
- Separar efeitos de regras de negócio.
    
- Gerar testes automatizados.
    
- Propor refatorações.
    

## 10.3. Agente de verificação

Pode coordenar a execução de ferramentas como:

- OpenJML.
    
- Lean.
    
- JUnit.
    
- jqwik.
    
- SonarQube.
    

Sua responsabilidade é interpretar os resultados e identificar quais obrigações foram demonstradas, quais falharam e quais precisam de análise adicional.

## 10.4. Agente de análise e correção

Quando uma verificação falha, o agente pode:

1. Analisar a mensagem do verificador.
    
2. Identificar a propriedade não demonstrada.
    
3. Examinar a implementação.
    
4. Propor uma correção.
    
5. Executar novamente a verificação.
    
6. Comparar os resultados.
    
7. Encaminhar a alteração para revisão.
    

A correção não deve ser aprovada automaticamente apenas porque uma nova execução terminou sem erros.

É necessário verificar se a implementação continua respeitando o requisito original.

## 10.5. Arquitetura de referência

```
                   AI ENGINEERING AGENT
                            |
             +--------------+--------------+
             |              |              |
             v              v              v
        SPECIFICATION  IMPLEMENTATION  ANALYSIS
             |              |              |
             +--------------+--------------+
                            |
                            v
                    SOURCE CODE + JML
                            |
                            v
                    VERIFICATION ENGINE
                            |
                 +----------+----------+
                 |                     |
                 v                     v
              OPENJML                LEAN
                 |                     |
                 +----------+----------+
                            |
                            v
                     TEST AUTOMATION
                            |
                  +---------+---------+
                  |                   |
                  v                   v
                 JUNIT              jqwik
                  |                   |
                  +---------+---------+
                            |
                            v
                       TEST REPORTS
                            |
                            v
                          XRAY
                            |
                            v
                       CI/CD GATES
                            |
                            v
                    APPROVAL / DEPLOYMENT
```

Essa arquitetura representa uma possibilidade de orquestração, não um produto ou framework pronto.

O agente coordena o trabalho, mas os mecanismos de verificação continuam sendo responsáveis por validar as propriedades que conseguem demonstrar.

Também é necessário controlar permissões, acesso ao repositório, execução de comandos, alterações de código e aprovação de mudanças.

---

# 11. Aplicabilidade em sistemas corporativos

A verificação formal não precisa ser aplicada indiscriminadamente.

Seu maior valor está nos componentes em que uma falha pode provocar consequências significativas.

## 11.1. Sistemas financeiros

Possíveis aplicações:

- Cálculo de juros.
    
- Amortização.
    
- Liquidação financeira.
    
- Transferências.
    
- Controle de limites.
    
- Conciliação.
    
- Regras de crédito.
    
- Controle de saldos.
    
- Processamento de eventos financeiros.
    

Exemplo de propriedade:

$$  
Saldo_{final} = Saldo_{inicial} - Valor_{débito}  
$$

Sob as hipóteses de uma operação válida, a propriedade deve ser demonstrada para a implementação correspondente.

Em sistemas distribuídos, também é necessário tratar idempotência, concorrência, atomicidade, consistência e recuperação de falhas.

Um contrato de método isolado não demonstra sozinho essas propriedades distribuídas.

## 11.2. Sistemas hospitalares e biomédicos

Possíveis aplicações:

- Cálculo de indicadores clínicos.
    
- Validação de intervalos e unidades de medida.
    
- Processamento de sinais fisiológicos.
    
- Controle de dosagens.
    
- Regras de alertas.
    
- Integração de resultados laboratoriais.
    
- Processamento de dados de equipamentos médicos.
    

Por exemplo, um componente que converte unidades de medida pode ter contratos formais para garantir a consistência dimensional e a validade dos valores.

Um algoritmo que classifica sinais fisiológicos pode possuir propriedades verificáveis sobre limites, entradas e transformações.

Isso não demonstra a validade clínica de um diagnóstico ou a segurança de um dispositivo completo. Esses objetivos exigem evidências adicionais, validação clínica e processos regulatórios apropriados.

## 11.3. Sistemas industriais e de controle

Possíveis aplicações:

- Controle de limites operacionais.
    
- Máquinas de estados.
    
- Protocolos de comunicação.
    
- Algoritmos de controle.
    
- Gerenciamento de recursos.
    
- Regras de segurança.
    
- Processamento de eventos.
    

Nesse contexto, a verificação formal pode ajudar a demonstrar que determinadas transições de estado não permitem configurações inválidas.

## 11.4. Sistemas distribuídos

Em aplicações distribuídas, as propriedades precisam ser analisadas em diferentes níveis.

Exemplos:

- Idempotência.
    
- Ordenação de eventos.
    
- Consistência de dados.
    
- Controle de concorrência.
    
- Recuperação de transações.
    
- Compensação de operações.
    
- Garantias de processamento.
    

Lean pode ser utilizado para formalizar propriedades de protocolos e modelos matemáticos.

OpenJML pode verificar componentes Java responsáveis por determinadas regras locais.

Entretanto, a correção de um serviço individual não demonstra automaticamente a correção de um fluxo distribuído completo.

Para isso, podem ser necessários modelos de estados, verificação de protocolos e técnicas específicas de sistemas distribuídos.

---

# 12. Arquitetura e seleção tecnológica

A escolha entre Java, Scala, Clojure, OpenJML e Lean deve considerar o problema que se pretende resolver.

Não existe vantagem arquitetural automática em utilizar todas essas tecnologias no mesmo sistema.

Uma arquitetura corporativa pode continuar utilizando Java como linguagem predominante e introduzir componentes funcionais ou formalmente verificados onde houver justificativa técnica.

## 12.1. Matriz de aplicação

|Tecnologia|Papel arquitetural|Quando utilizar|
|---|---|---|
|Java|Implementação de serviços e aplicações|Sistemas corporativos e integração com ecossistema JVM.|
|Scala|Domínio funcional e processamento|Tipagem expressiva, composição e processamento de dados.|
|Clojure|Transformações e estado concorrente|Processamento funcional e estruturas persistentes.|
|OpenJML|Verificação de contratos Java|Componentes críticos com implementação Java.|
|Lean|Formalização matemática|Algoritmos, modelos e propriedades que exigem provas.|
|JUnit|Testes automatizados|Validação de comportamentos executáveis.|
|jqwik|Testes baseados em propriedades|Exploração de entradas e invariantes executáveis.|
|Xray|Gestão da qualidade|Rastreabilidade de requisitos, testes e execuções.|

## 12.2. Estratégia incremental

Uma adoção sustentável pode seguir esta sequência:

**Fase 1 — Identificação de criticidade**

Identificar componentes cujas falhas possuem maior impacto.

**Fase 2 — Formalização de requisitos**

Transformar regras importantes em propriedades explícitas e verificáveis.

**Fase 3 — Contratos**

Introduzir Design by Contract nos componentes selecionados.

**Fase 4 — Verificação**

Executar OpenJML ou utilizar Lean para propriedades matemáticas específicas.

**Fase 5 — Testes complementares**

Integrar testes unitários, de integração e baseados em propriedades.

**Fase 6 — Pipeline**

Automatizar as verificações e registrar evidências.

**Fase 7 — Agentes de IA**

Introduzir agentes para auxiliar na especificação, implementação, análise de falhas e manutenção dos contratos.

Essa evolução evita transformar a adoção de métodos formais em uma iniciativa de reescrita desnecessária de toda a plataforma.

---

# 13. Limitações e desafios

Apesar de seus benefícios, a Engenharia de Software Formal apresenta desafios que precisam ser considerados.

## 13.1. Custo de especificação

Contratos formais exigem conhecimento do domínio e capacidade de expressar propriedades matematicamente.

Nem todos os requisitos são simples de formalizar.

## 13.2. Complexidade das provas

Algoritmos e estruturas mais complexos podem exigir lemas auxiliares, invariantes elaborados e decomposição das obrigações de prova.

## 13.3. Limitações das ferramentas

Cada ferramenta possui um escopo de suporte, limitações e requisitos de configuração.

Não se deve presumir que todo código Java possa ser integralmente verificado pelo OpenJML ou que toda propriedade seja facilmente demonstrável por um solver.

## 13.4. Manutenção dos contratos

Quando as regras de negócio mudam, as especificações precisam acompanhar essas alterações.

Contratos desatualizados podem produzir verificações tecnicamente válidas, mas inadequadas ao comportamento esperado pelo negócio.

## 13.5. Integração com sistemas externos

A verificação de um método não demonstra automaticamente a correção de:

- Bancos de dados.
    
- Infraestrutura de rede.
    
- Sistemas externos.
    
- Serviços distribuídos.
    
- Dispositivos físicos.
    
- Processos operacionais.
    

Esses elementos exigem modelagem e estratégias adicionais.

## 13.6. Inteligência artificial e confiança

Agentes de IA podem produzir especificações incompletas, implementações incorretas ou provas para propriedades que não representam corretamente o requisito original.

A arquitetura deve separar claramente:

- Geração de propostas.
    
- Revisão de especificações.
    
- Execução de verificadores.
    
- Aprovação de alterações.
    
- Responsabilidade técnica.
    

O resultado do verificador é uma evidência sobre uma propriedade formalizada, não uma certificação automática de todo o sistema.

---

# 14. Evolução: uma Engenharia de Software orientada a propriedades

A combinação dessas tecnologias permite evoluir o processo de desenvolvimento em direção a um modelo no qual as propriedades do sistema passam a ser artefatos de engenharia.

Em vez de manter apenas requisitos, código e testes, o projeto também passa a manter:

- Especificações formais.
    
- Contratos de componentes.
    
- Invariantes de domínio.
    
- Demonstrações matemáticas.
    
- Testes baseados em propriedades.
    
- Evidências de verificação.
    
- Rastreabilidade entre requisitos e implementações.
    

Essa abordagem abre possibilidades para uma nova organização do trabalho de engenharia.

## 14.1. Software Engineering com assistência de IA

O agente de IA pode atuar em diferentes etapas:

|Etapa|Contribuição do agente|
|---|---|
|Análise|Interpretar requisitos e identificar propriedades críticas.|
|Especificação|Propor contratos formais.|
|Desenvolvimento|Gerar implementações compatíveis com os contratos.|
|Verificação|Acionar ferramentas e interpretar resultados.|
|Correção|Propor alterações diante de falhas.|
|Testes|Gerar cenários e propriedades executáveis.|
|Manutenção|Identificar contratos afetados por mudanças.|
|Auditoria|Organizar evidências e rastreabilidade.|

O papel do engenheiro de software passa a incluir a definição das propriedades que precisam ser garantidas e a avaliação das evidências produzidas.

## 14.2. Novas responsabilidades profissionais

Essa abordagem aproxima diferentes especialidades:

- Software Engineer.
    
- Software Architect.
    
- Formal Methods Engineer.
    
- Verification Engineer.
    
- QA Automation Engineer.
    
- AI Engineer.
    
- Reliability Engineer.
    

A verificação formal não é uma responsabilidade exclusiva do Tester.

O desenvolvedor participa da implementação e dos contratos; o arquiteto define a estratégia e os limites da verificação; especialistas em métodos formais elaboram modelos e demonstrações; profissionais de qualidade integram as evidências ao processo de validação.

A inteligência artificial pode auxiliar todas essas funções, sem substituir a responsabilidade técnica dos profissionais.

---

# 15. Conclusão

A Engenharia de Software Formal representa uma evolução importante na maneira de projetar, implementar e validar sistemas computacionais.

O desenvolvimento deixa de depender exclusivamente da implementação de funcionalidades e da execução de cenários de teste, passando a incorporar especificações explícitas e propriedades que podem ser verificadas matematicamente.

OpenJML demonstra que é possível introduzir contratos formais diretamente em aplicações Java, sem abandonar o ecossistema tradicional de desenvolvimento.

Lean 4 amplia essa possibilidade ao permitir a construção de modelos matemáticos, algoritmos funcionais e demonstrações verificadas por um núcleo lógico.

Scala e Clojure contribuem com abordagens funcionais que favorecem imutabilidade, composição, previsibilidade e controle de estado.

JUnit, Property-Based Testing e Xray continuam desempenhando papéis fundamentais na validação executável e na gestão da qualidade.

A arquitetura que emerge dessa combinação não depende de uma única linguagem ou ferramenta. Ela depende da capacidade de organizar requisitos, contratos, implementações, provas e evidências dentro de um processo coerente de engenharia.

A inteligência artificial acrescenta uma nova dimensão: agentes podem participar da especificação, implementação, análise e manutenção dessas propriedades, utilizando ferramentas formais como mecanismos independentes de validação.

O aspecto mais relevante não é simplesmente automatizar a produção de código, mas estabelecer um processo no qual o código produzido possa ser confrontado com propriedades explícitas e verificáveis.

**O avanço está em transformar a correção esperada do software em um conjunto de propriedades formalizadas, rastreáveis e verificáveis, incorporadas ao próprio ciclo de engenharia.**

---

# 16. Referências técnicas

## 16.1. OpenJML e Java Modeling Language

1. **OpenJML — Official Project.** Ferramenta de verificação formal para programas Java anotados com JML.  
    [https://www.openjml.org/](https://www.openjml.org/)
    
2. **OpenJML — Introduction.** Introdução à linguagem JML, verificação estática e verificação em tempo de execução.  
    [https://www.openjml.org/documentation/introduction.html](https://www.openjml.org/documentation/introduction.html)
    
3. **OpenJML — JML Tutorial.** Documentação de sintaxe, contratos, pré-condições e pós-condições.  
    [https://www.openjml.org/tutorial/](https://www.openjml.org/tutorial/)
    
4. **OpenJML — JML Reference Manual.** Referência técnica das construções da linguagem, incluindo `measured_by`.  
    [https://www.openjml.org/documentation/JML_Reference_Manual.pdf](https://www.openjml.org/documentation/JML_Reference_Manual.pdf)
    
5. **OpenJML — User Guide.** Guia de utilização, configuração e limitações da implementação.  
    [https://www.openjml.org/documentation/OpenJMLUserGuide.pdf](https://www.openjml.org/documentation/OpenJMLUserGuide.pdf)
    

## 16.2. Lean 4 e métodos formais

6. **Lean 4 — Official Documentation.** Documentação da linguagem e do assistente de provas.  
    [https://lean-lang.org/](https://lean-lang.org/)
    
7. **The Lean Language Reference.** Referência formal da linguagem Lean 4.  
    [https://lean-lang.org/doc/reference/latest/](https://lean-lang.org/doc/reference/latest/)
    
8. **Theorem Proving in Lean 4.** Material de estudo sobre teoria dos tipos dependentes e demonstração de teoremas.  
    [https://lean-lang.org/theorem_proving_in_lean4/](https://lean-lang.org/theorem_proving_in_lean4/)
    
9. de Moura, L.; Ullrich, S. **The Lean 4 Theorem Prover and Programming Language.**  
    [https://lean-lang.org/papers/lean4.pdf](https://lean-lang.org/papers/lean4.pdf)
    

## 16.3. Programação funcional

10. **Scala 3 — Official Documentation.** Linguagem funcional e orientada a objetos na JVM.  
    [https://docs.scala-lang.org/scala3/book/](https://docs.scala-lang.org/scala3/book/)
    
11. **Scala 3 — Functional Programming.** Fundamentos de programação funcional, funções puras e imutabilidade.  
    [https://docs.scala-lang.org/scala3/book/fp-intro.html](https://docs.scala-lang.org/scala3/book/fp-intro.html)
    
12. **Clojure — Official Documentation.** Linguagem funcional, estruturas persistentes e recursos de concorrência.  
    [https://clojure.org/](https://clojure.org/)
    
13. **Clojure — Data Structures.** Estruturas de dados imutáveis e persistentes.  
    [https://clojure.org/reference/data_structures](https://clojure.org/reference/data_structures)
    
14. **Clojure — Refs and Transactions.** Software Transactional Memory e controle transacional de estado.  
    [https://clojure.org/reference/refs](https://clojure.org/reference/refs)
    

## 16.4. Solvers e verificação

15. **Z3 Theorem Prover.** Solver SMT para problemas de satisfatibilidade e raciocínio lógico.  
    [https://github.com/Z3Prover/z3](https://github.com/Z3Prover/z3)
    
16. **SMT-LIB.** Linguagem e padrões para especificação de problemas SMT.  
    [https://smt-lib.org/](https://smt-lib.org/)
    

## 16.5. Testes e qualidade

17. **JUnit 5.** Framework de testes para Java.  
    [https://junit.org/junit5/](https://junit.org/junit5/)
    
18. **jqwik.** Framework de Property-Based Testing para Java.  
    [https://jqwik.net/](https://jqwik.net/)
    
19. **JaCoCo.** Ferramenta de análise de cobertura de código Java.  
    [https://www.jacoco.org/](https://www.jacoco.org/)
    
20. **SonarQube.** Plataforma de análise de qualidade e segurança de código.  
    [https://www.sonarsource.com/products/sonarqube/](https://www.sonarsource.com/products/sonarqube/)
    
21. **Xray Test Management.** Gestão do ciclo de vida de testes e rastreabilidade no Jira.  
    [https://docs.getxray.app/](https://docs.getxray.app/)
    

---

## 17. Glossário

| Termo                             | Definição                                                                      |
| --------------------------------- | ------------------------------------------------------------------------------ |
| Formal Methods                    | Técnicas matemáticas para especificar e verificar sistemas.                    |
| Design by Contract                | Desenvolvimento baseado em pré-condições, pós-condições e invariantes.         |
| JML                               | Java Modeling Language.                                                        |
| OpenJML                           | Ferramenta de especificação e verificação de programas Java.                   |
| Lean                              | Linguagem funcional e assistente de demonstração de teoremas.                  |
| SMT                               | Satisfiability Modulo Theories.                                                |
| Functional Programming            | Paradigma baseado em funções, composição e controle de efeitos.                |
| Immutability                      | Propriedade de valores que não são modificados após sua criação.               |
| Persistent Data Structures        | Estruturas que permitem produzir novas versões preservando versões anteriores. |
| Property-Based Testing            | Testes baseados em propriedades e geração de entradas.                         |
| Functional Core, Imperative Shell | Separação entre lógica funcional e efeitos externos.                           |
| CI/CD                             | Integração e entrega contínuas.                                                |
| AI Agent Engineering              | Engenharia de agentes de IA capazes de executar e coordenar tarefas.           |
| Verification Engineer             | Profissional especializado na verificação de propriedades de sistemas.         |


