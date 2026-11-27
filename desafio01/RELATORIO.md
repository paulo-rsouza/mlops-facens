# Desafio 1: relatório

**Aluno(a):**

## 1. Versões dos dados

Rode o comando abaixo e complete a tabela com os 8 primeiros caracteres de cada md5:

```bash
for tag in dados-v1 dados-v2 dados-v3; do
  echo "$tag $(git show $tag:data/raw/bike.csv.dvc | awk '/md5/{print $3}')"
done
```

| Tag | md5 (8 primeiros caracteres) | Período |
|---|---|---|
| `dados-v1` | `fc7d423a` | 01/01/2011 a 31/12/2011 |
| `dados-v2` | `11e40c60`| 01/01/2011 a 30/06/2012 |
| `dados-v3` | `7747b2ef`| 01/01/2011 a 31/12/2012 |

## 2. Comparação no mesmo teste

Copie os números de `reports/comparacao.json`.

**Período do teste:** ___ a ___ (___ linhas)

| Alias | Versão | RMSE | MAE | R² |
|---|---|---|---|---|
| `@champion` |`8` |`145.449` |`96.778` |`0.186` |
| `@challenger` |`10` |`64.602` |`43.847` |`0.839` |

## 3. Decisão

**Promovido ou rejeitado?**
A versão 10 foi promovida e virou o @champion

O modelo challenger, versão 10, apresentou desempenho superior ao champion, versão 8, no mesmo conjunto de teste. O RMSE diminuiu de 145,449 para 64,602, uma redução de aproximadamente 55,6%, e o R² aumentou de 0,186 para 0,839. Portanto, o challenger demonstrou maior precisão nas previsões e deve substituir o champion.

**Justificativa (2 a 3 frases):**

## 4. O que cada ferramenta fez nesse projeto?

**Pergunta 01:**
Com suas palavras, quais os dois usos do DVC nesse projeto?

O DVC tem duas funções principais: a primeira é controlar as versões dos dados, mantendo o CSV fora do Git e armazenando nele apenas o arquivo .dvc com o hash. Com as tags dados-v1, dados-v2 e dados-v3, é possível recuperar versões anteriores. A segunda é gerenciar o pipeline, registrando as etapas no dvc.yaml. O comando dvc repro executa novamente apenas as etapas que sofreram alterações.

**Pergunta 02:**
Com suas palavras, para que serve o MLflow nesse projeto?

O MLflow permite armazenar informações de cada treinamento, como parâmetros, métricas e modelos, facilitando a comparação entre os experimentos. No Model Registry, os modelos são organizados por versões, e o alias @champion identifica o modelo principal. Ao substituí-lo, ficam registrados o motivo da mudança e a versão anterior, permitindo recuperar o modelo antigo se necessário.

