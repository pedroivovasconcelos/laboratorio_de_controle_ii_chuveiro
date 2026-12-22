# Laboratório de Controle II — controlador de chuveiro

Refatoração em Python, orientada a objetos, do antigo código em C do experimento de controle de temperatura de um chuveiro (Laboratório de Controle II, Engenharia de Controle e Automação, Escola de Engenharia da UFMG). A refatoração corrigiu bugs, melhorou a legibilidade, acrescentou funcionalidades e dividiu o código monolítico em classes.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/shower-dark.svg">
  <img src="docs/images/shower-light.svg" width="560" alt="Temperatura que sobe, passa do alvo e estabiliza nele">
</picture>

A temperatura passa do alvo, oscila e estabiliza. Curva ilustrativa.

**Pedro Ivo Vasconcelos — Engenharia de Controle e Automação — Escola de Engenharia UFMG**

<p align='center'>
<a href="https://github.com/pedroivovasconcelos/">
  <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" />
</a>
<a href="https://www.linkedin.com/in/pedro-ivo-vasconcelos-bb4632a5/">
  <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>
</p>

**Status:** projeto acadêmico, mantido como arquivo. O código foi escrito em inglês e os comentários e a documentação estão em português.

## Estrutura

- `shower.py` — ponto de entrada: define set point, período de amostragem, número de amostras e prioridade de tempo real; inicia o controlador e as cargas e, ao final, calcula e grava as estatísticas.
- `board_controller.py` — `BoardController`: leitura (`Dev1/ai0`) e escrita (`Dev1/ao0`) na placa NI-DAQmx num laço periódico com escalonamento `SCHED_FIFO`.
- `loads_threads.py` — `Loads`: threads de carga (processamento e escrita em arquivo) para testar o determinismo do laço.
- `real_time_screen.py` — `ControllerWindow`: janela Tkinter com gráfico Matplotlib em tempo real.
- `digital_filter.py` — `DigitalFilter`: filtro digital de primeira ordem (SciPy `lfilter`).
- `statistics.py` — `Statistics`: estatísticas dos tempos de execução, salvas em `Tempo.csv`.
- `write_data.py` — utilitário para gravar CSV.
- `pi.py` — esboço incompleto de um controlador PI (não é importado pelos demais módulos).
- `control_calculator/` — notebooks de cálculo do controlador.

## Como executar

Requer Linux (escalonamento `SCHED_FIFO`), Python 3.9+ e uma placa National Instruments com o driver NI-DAQmx instalado e o dispositivo configurado como `Dev1`.

```sh
pip install nidaqmx numpy scipy pandas matplotlib
sudo python shower.py
```

O `sudo` é necessário para a prioridade de tempo real. O Tkinter precisa estar disponível no Python do sistema (no Ubuntu, pacote `python3-tk`). As saídas (`Tempo.csv`, `thread_load_file.csv`) são gravadas no diretório atual.

Documentação da NI-DAQmx: https://nidaqmx-python.readthedocs.io/en/latest/
