# DIO_Excel_Controle_Investimento
Trabalho de bootcamp - Santander - Excel com Inteligência Artificial - 2º Semestre

<section>
<h3>Olá, eu sou o Álvaro Monteiro.</h3>
Este projeto tem a função de informar o aprendizado feito no módulo 1 do bootcamp.
<br>Aqui iremos demonstrar as principais formulas aprendidas e como foram empregadas. </br>
</br>
</section>

# Simulação de Investimentos em FIIs 

Este repositório apresenta uma planilha de simulação de investimentos em Fundos Imobiliários (FIIs),
com foco em projeção de patrimônio, renda passiva e comparação de cenários ao longo do tempo.

## 📁 Estrutura do Projeto

- **/planilha**  
  Contém a planilha principal de simulação em Excel.

- **/imagens**  
  Imagens e gráficos exportados da planilha para visualização rápida no GitHub.

- **/docs**  
  Premissas, limitações do modelo e observações metodológicas.

## 📊 Planilha de Simulação

Arquivo:  
`planilha/Simulacao_Investimentos_FIIs.xlsx`

### Abas existentes
- **Perfis**  
  Define parâmetros base como:
  - Valor inicial investido  
  - Aporte mensal  
  - Taxa de crescimento  
  - Dividend Yield esperado  

- **Cenário Detalhado**  
  Evolução mês a mês do investimento, com:
  - Aportes
  - Patrimônio acumulado
  - Proventos mensais

- **Cenário Consolidado**  
  Visão resumida dos resultados finais do período.

- **Cenário Detalhado Consolidado**  
  Consolidação comparativa entre outros investimentos .

## ✏️ Onde inserir dados na planilha

Os campos de entrada estão concentrados principalmente:
- Na aba **Perfis**
- Nas colunas de:
  - Aporte inicial
  - Aporte recorrente
  - Taxa de rendimento
  - Percentual de reinvestimento dos dividendos

⚠️ Recomenda-se alterar **apenas células de entrada, ou seja, que estão em cor branca de fundo**, evitando modificar fórmulas.

## 🧮 Principais Fórmulas Utilizadas

- **Patrimônio Acumulado**  
  Soma do patrimônio anterior + aporte + reinvestimento de proventos.

- **Renda Mensal (Dividendos)**  
  ```text
  Patrimônio Atual × Dividend Yield

- **Taxa Acumulada**
  ```text
  Usamos a fórmula Mult, pois e uma versão anterior a fórmula Product

- **Busca de Dados**
  ```text
  Usamos fórmula ProcV

- **Criação de séries de indices aleatorios**
  ```text
  Usamos a fórmula Aleatorioentre

- **Apresentação de dados com Formatação Condicional**
  <br>
  Para tal usamos a fórmula de condição SE para termos somente 3 valores com isto conseguimos ter </br>
  Três tipos de setas: <br><img src="imagens/seta-verde.JPG" width="50" alt="Seta verde"> <img src="imagens/seta-vermelha.JPG" width="50" alt="Seta vermelha"> <img src="imagens/seta-amarela.JPG" width="50" alt="Seta amarela"></br>

## 🧮 Principais Recursos Utilizadas

- **Segmetação de Dados**  
  Utilizamos a segmetação para que o usuário poss ver de forma mais clara a combinação de investimentos e períodos.


## 👨‍💻 Desenvolvedor
<p>
    <p>&nbsp&nbsp&nbspAlvaro Monteiro<br>
    &nbsp&nbsp&nbsp
    <a href="https://github.com/Alvaro-MSJR">
    GitHub</a>&nbsp;|&nbsp;
    <a href="www.linkedin.com/in/alvaro-monteiro-silva">LinkedIn</a>
&nbsp;|&nbsp;</p>
</p>
<br/><br/>
<p>

---
⌨️ conteúdo por [Alvaro Monteiro](https://github.com/Alvaro-MSJR)