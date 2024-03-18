# Bem-vindo ao Wiki do Escalonador-RoundRobin-C!

Este Wiki é dedicado ao escalonador Round Robin implementado em C. Aqui você encontrará informações detalhadas sobre o funcionamento do código-fonte, instruções de uso, exemplos de entrada e saída, além de recursos adicionais.

### O que é o Escalonador-RoundRobin-C?

O Escalonador-RoundRobin-C é um programa em linguagem C que simula o funcionamento de um escalonador de processos utilizando o algoritmo Round Robin. Ele permite a execução de múltiplos processos, atribuindo a cada um deles um intervalo de tempo de CPU, conhecido como quantum.

### Funcionalidades Principais:

- **Leitura de Dados**: O programa lê os detalhes dos processos de um arquivo de entrada, incluindo identificador, duração da execução, tempo de chegada e tempos de I/O (se houver).
  
- **Execução dos Processos**: Os processos são executados de acordo com o quantum definido pelo usuário. O escalonador acompanha o tempo de execução de cada processo e realiza operações de I/O conforme necessário.
  
- **Saída Detalhada**: Durante a execução, o programa gera saídas detalhadas para acompanhar o progresso da simulação, incluindo eventos de chegada, operações de I/O e finalização de quantum.

- **Liberação de Memória**: Ao final da execução, o código libera a memória alocada dinamicamente, garantindo eficiência e prevenindo vazamentos de memória.

### Como Usar:

Para utilizar o Escalonador-RoundRobin-C, basta compilar o código-fonte em um ambiente compatível com C. Após a compilação, execute o programa fornecendo um arquivo de entrada contendo os detalhes dos processos. O programa então simulará a execução dos processos e gerará saídas correspondentes.

Esperamos que este Wiki seja útil para compreender e utilizar o Escalonador-RoundRobin-C. Agradecemos por seu interesse!