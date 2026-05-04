# Engenharia de Software com Python: Qualidade, Herança e Composição

## 🎯 Contexto e Objetivos
Este caderno temático explora os pilares da **Engenharia de Software no ecossistema Python**, focando na transição de scripts rápidos para sistemas empresariais escaláveis. O objetivo central é dominar a escrita de código "Pythonic" e entender as decisões arquiteturais críticas entre **Herança e Composição**, além da aplicação estratégica de **Design Patterns**.

**Objetivos de estudo:**
*   Aplicar os princípios do **Zen do Python (PEP 20)** e as normas de estilo da **PEP 8**.
*   Diferenciar relacionamentos **"é um"** (herança) de **"tem um"** (composição).
*   Identificar e refatorar **"code smells"** para melhorar a manutenibilidade.
*   Utilizar padrões como **Strategy** para desacoplar algoritmos e aumentar a flexibilidade.

## 📚 Curadoria de Fontes
As seguintes fontes foram selecionadas pela sua autoridade e clareza técnica:
1.  **Real Python:** *Inheritance and Composition: A Python OOP Guide* — Guia definitivo sobre modelagem de classes. [Acesse aqui](https://realpython.com/inheritance-composition-python/)
2.  **TestDriven.io:** *Clean Code in Python* — Focado em padrões, princípios SOLID e legibilidade. [Acesse aqui](https://testdriven.io/blog/clean-code-python/)
3.  **Refactoring.Guru:** *Design Patterns in Python* — Catálogo visual e prático de padrões de projeto. [Acesse aqui](https://refactoring.guru/design-patterns/python)
4.  **Python.org:** *PEP 20 (The Zen of Python) & PEP 8* — As fundações filosóficas e estéticas da linguagem. [Acesse aqui](https://www.cs.odu.edu/~tkennedy/cs263/s26/Public/perspectivePEP20/index.html)

## 🛠 Engenharia de Prompts e "Cicatrizes"
Nesta seção, documento o processo de extração de conhecimento via IA.

### Perguntas Estratégicas e Variações
1.  **Prompt Inicial:** "Quais as diferenças entre herança e composição?"
    *   *Resultado:* Resposta genérica focada em teoria de POO.
2.  **Prompt Refinado (Estratégico):** "Como o Python implementa herança múltipla e qual o impacto do MRO (Method Resolution Order) no problema do diamante?"
    *   *Referência obtida:* Detalhes sobre como o Python busca atributos e como a herança múltipla pode causar confusão se não for bem desenhada.
3.  **Prompt de Refatoração:** "Dê um exemplo de como o padrão Strategy substitui blocos de if/elif em Python."
    *   *Referência obtida:* O Strategy encapsula algoritmos em classes/funções intercambiáveis, limpando o contexto da classe principal.

## 🧠 Troubleshooting (Cicatrizes)
*   **Dificuldade:** Distinguir quando a herança é realmente necessária.
*   **Solução:** Foi necessário aplicar o **Princípio de Substituição de Liskov**. Se uma subclasse não puder substituir a classe base sem quebrar o programa (ex: Quadrado herdando de Retângulo), a herança está incorreta.
*   **Lição:** O mercado valoriza o uso de **Duck Typing** em Python, que prioriza o comportamento do objeto ("o que ele faz") sobre sua hierarquia ("o que ele é").

## 📖 Miniguia de Estudo (Entrega Final)

### Resumos Estruturados
*   **Qualidade de Código:** A legibilidade é prioridade ("Readability counts"). O uso de ferramentas como **Ruff** e **Black** automatiza a conformidade com a PEP 8, reduzindo discussões sobre estilo.
*   **Herança:** Útil para especialização clara. Deve-se evitar a "explosão de classes" onde a hierarquia se torna rígida demais para mudanças.
*   **Composição:** Oferece acoplamento fraco. Permite mudar o comportamento de um objeto em tempo de execução ao trocar seus componentes (políticas).
*   **Padrões de Projeto:** Muitos padrões clássicos são "nativos" em Python. Por exemplo, o padrão **Singleton** é frequentemente substituído pelo sistema de módulos da linguagem.

### Glossário de Conceitos
*   **Pythonic:** Código que segue os idiomas e a filosofia nativa da linguagem.
*   **Liskov Substitution Principle (LSP):** Uma subclasse deve ser perfeitamente substituível por sua classe base.
*   **Duck Typing:** Determinação do tipo de um objeto por seus métodos e atributos, não por sua herança.
*   **Code Smell:** Um indicador superficial que geralmente corresponde a um problema mais profundo no design do código.
*   **MRO (Method Resolution Order):** A ordem em que o Python busca por métodos em uma hierarquia de herança múltipla.

### Prompts Reutilizáveis para Revisão
*   "Resuma as regras da PEP 8 para nomenclatura de classes, funções e constantes".
*   "Explique a diferença entre herança de interface e herança de implementação em Python".
*   "Como posso usar decoradores para implementar o padrão Decorador de forma Pythonica?".
*   "Identifique 'code smells' neste trecho de código e sugira refatorações baseadas em padrões de projeto".
