# 📚 Gerador de Tabuadas

Projeto simples desenvolvido com **HTML, CSS e JavaScript** que gera automaticamente as tabuadas do **1 ao 10** ao clicar em um botão.

---

## 🚀 Funcionalidades

- ✔ Gera automaticamente as tabuadas do 1 ao 10  
- ✔ Exibe os resultados organizados em cards  
- ✔ Layout moderno e responsivo  
- ✔ Código simples e didático  

---

## 🛠 Tecnologias Utilizadas

- HTML5  
- CSS3  
- JavaScript (ES6)  

---

## 📂 Estrutura do Projeto

O projeto está organizado em um único arquivo `.html`, contendo:

- Estrutura HTML  
- Estilização interna com CSS  
- Script JavaScript para gerar as tabuadas  

---

## 🧠 Lógica do Funcionamento

A função `gerarTabuadas()` é chamada ao clicar no botão.

Ela utiliza:

- 🔁 **Laço externo (`for`)** → Gera as tabuadas de 1 a 10  
- 🔁 **Laço interno (`for`)** → Calcula cada multiplicação de 1 a 10  
- 🧮 Multiplicação usando `i * j`  
- 🖥 Inserção dinâmica do conteúdo no HTML usando:

```javascript
document.getElementById("resultado").innerHTML = conteudo;
