# Exclusão Mútua com a instrução Exchange

Demonstração em Java de **condição de corrida** e de **exclusão mútua** com um *spinlock* baseado na instrução EXCHANGE (XCHG/TSL), simulada com `AtomicInteger.getAndSet`.

![Java](https://img.shields.io/badge/Java-17%2B-orange)

## Contexto

Trabalho da disciplina **Sistemas Operacionais** (Ciência da Computação, IFC Campus Rio do Sul), sobre o problema da região crítica e soluções com suporte de hardware.

## O que tem

| Arquivo | O que mostra |
|---|---|
| `ExclusaoMutuaExchange.java` | Duas threads fazem `contador++` 1.000.000 de vezes cada. Roda primeiro **sem** exclusão mútua (o total sai menor que 2.000.000 por causa da condição de corrida) e depois **com** o lock (total correto). |
| `Analogia.java` | A mesma ideia como analogia: duas pessoas (threads) usando um banheiro com uma "chave". Sem a chave, as duas entram ao mesmo tempo e o programa avisa; com a chave, uma espera a outra sair. |

### Como o lock funciona

```java
static int exchange(int novoValor) { return lock.getAndSet(novoValor); } // troca atômica

static void entrarRegiaoCritica() { while (exchange(1) == 1) { } }        // espera ocupada
static void sairRegiaoCritica()   { exchange(0); }
```

`getAndSet` grava o novo valor e devolve o antigo numa operação indivisível (a JVM usa a instrução atômica do processador). Só a thread que lê `0` entra; as outras ficam em *busy waiting* até o lock voltar a `0`. Os comentários no código explicam cada passo.

## Pré-requisitos

- JDK 17 ou superior (testado com JDK 21)

## Como rodar

```bash
javac -encoding UTF-8 -d out *.java
java -cp out ExclusaoMutuaExchange
java -cp out Analogia
```

Exemplo de saída do `ExclusaoMutuaExchange` (o valor "sem exclusão" muda a cada execução):

```
=== SEM exclusao mutua ===
Esperado: 2000000
Obtido:   1187342
Resultado ERRADO (condicao de corrida)

=== COM exclusao mutua (EXCHANGE) ===
Esperado: 2000000
Obtido:   2000000
Resultado CORRETO
```

## Estrutura

```
.
├── ExclusaoMutuaExchange.java
└── Analogia.java
```

## Status e próximos passos

Concluído. Ideias:

- Medir e mostrar o tempo das duas execuções, para evidenciar o custo da espera ocupada
- Comparar com `synchronized`, `ReentrantLock` e `AtomicInteger.incrementAndGet()`
- Adicionar `Thread.onSpinWait()` no laço de espera

## Autoria

Desenvolvido por [Geovana Blasius](https://github.com/GeovanaBlasius) · Ciência da Computação, IFC Campus Rio do Sul
