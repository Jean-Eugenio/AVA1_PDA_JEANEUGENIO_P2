# 🔒 Sincronização de Threads em Python: Race Conditions & Locks

Este projeto demonstra na prática o problema de **condição de corrida (race condition)** ao compartilhar variáveis entre múltiplas threads e como resolver isso utilizando mecanismos de exclusão mútua (`threading.Lock`).

## 📊 O Projeto

O script simula um cenário onde 5 threads tentam incrementar o mesmo contador global 1.200 vezes cada, totalizando um resultado esperado de **6.000 incrementos**. O código testa duas abordagens:

### ❌ Abordagem Sem Lock (Incorreta)
As threads acessam e modificam a variável global ao mesmo tempo. Uma thread lê o valor antigo antes que a outra termine de salvar a alteração, causando perda de dados.
* **Resultado:** O valor final fica muito abaixo de 6.000 (imprevisível a cada execução).

###  Abordagem Com Lock (Correta)
Garante a exclusão mútua usando o gerenciador de contexto `with lock:`. Apenas uma thread por vez entra na **seção crítica** para ler, pausar e escrever o novo valor.
* **Resultado:** O valor final é exatamente o esperado (**6.000**).

## 🛠️ Tecnologias e Conceitos

* **Python 3** (Módulos nativos `threading` e `time`).
* **Race Condition (Condição de Corrida):** Erro de concorrência onde o resultado depende da ordem de execução das threads.
* **Mutex / Lock:** Mecanismo de sincronização que impede que duas threads acessem o mesmo recurso simultaneamente.
* **Seção Crítica:** Trecho de código protegido que acessa recursos compartilhados.

## 🚀 Como Executar

1. Certifique-se de ter o Python instalado.
2. Execute o script no terminal:
   ```bash
   python nome_do_seu_arquivo.py
   ```
