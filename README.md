# apachePOI

Exemplo de **exportação de planilha Excel** em Java usando a biblioteca **Apache POI**.

## 🧰 Stack

- Java
- Apache POI 3.10.1
- Lombok
- Maven

## 🏗️ O que faz

Gera um arquivo Excel a partir de uma lista de objetos `Aluno`, criando a planilha, o cabeçalho e preenchendo as linhas com os dados.

```
export/  → ExportaExcel  (monta a planilha e grava o arquivo)
         → Aluno         (modelo exportado)
```

## ▶️ Como rodar

```bash
mvn clean package
# executar a classe ExportaExcel (método main)
```

A classe `ExportaExcel` cria a planilha **"Alunos"** e grava o arquivo Excel no caminho configurado em `FileOutputStream`.

> Ajuste o caminho de saída do arquivo na classe `ExportaExcel` antes de executar.

## 💡 Objetivo

Exemplo direto de **geração de relatórios/planilhas** com Apache POI — útil como base para exportações em sistemas Java.
