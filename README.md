# Tutorial Spark Introdutório

Notebook introdutório de **Apache Spark / PySpark**: criação de RDDs, operações `map`/`reduce`/`reduceByKey`, contagem de palavras e estimativa de π.

## Problema resolvido

Demonstrar conceitos básicos de paralelização com Spark usando exemplos simples (word count e estimativa de π).

## Abordagem

- preparação do ambiente Spark;
- criação de RDDs;
- operações `map`, `reduce` e `reduceByKey`;
- exemplo de word count;
- simulação para estimativa de π.

## Stack

- Python 3.11+
- Jupyter Notebook
- PySpark 4
- findspark
- numpy
- **Java (JDK 17 ou 21)** instalado e no `PATH`

## Origem e portabilidade

Este notebook foi escrito originalmente no **Google Colab**: as primeiras células instalam
o Java (`apt-get`) e baixam/extraem o Spark. O `requirements.txt` já inclui `pyspark`, que
**embute o Spark**, então em uma máquina local você não precisa do bootstrap do Colab.

Para rodar em qualquer máquina:

1. instale um JDK (17 ou 21; o PySpark 4 não roda em Java 8 ou 11) e confirme que `java` está no `PATH`;
2. `pip install -r requirements.txt` (instala o `pyspark`);
3. **pule as células de bootstrap do Colab** (`apt-get`, `wget`, `tar`, `findspark` e `JAVA_HOME`/`SPARK_HOME`)
   e execute a partir de `words = "ser ou nao ser".split()`.

Ajuste aplicado para portabilidade: o `SPARK_HOME` deixou de apontar para o caminho absoluto
do Colab (`/content/...`) e passou a usar caminho relativo. Se optar por usar o bootstrap
`wget`/`tar`, o Spark é extraído na pasta atual; a célula que define `JAVA_HOME` deve ser
ajustada para o caminho do seu JDK (ou removida, deixando o Spark usar o Java do sistema).

Atenção: o bootstrap baixa o **Spark 3.2.1** (com JDK 8), versão diferente da instalada pelo
`requirements.txt`. Ele funciona no Python 3.10, mas falha no Python 3.12 com
`PicklingError: Could not serialize object`. Em um Python recente, inclusive no Colab, prefira o `pyspark` do `requirements.txt`.

## Como executar (local)

```bash
# 1. ambiente virtual
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # Linux/macOS

# 2. dependências (inclui pyspark)
pip install -r requirements.txt

# 3. garanta o Java instalado (java -version)

# 4. abra o notebook e rode as células (pulando o bootstrap do Colab)
jupyter notebook notebooks/tutorial-spark.ipynb
```

## Resultado esperado

Lista de frequência de palavras processada via RDD e uma aproximação numérica de π.
