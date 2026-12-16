<div align="center">

<img src="./assets/images/banner.png" alt="Banner do Sistema Web de Triagem" width="100%">

# 🩺 Sistema Web de Triagem

**Sintomas e sinais vitais transformados em um nível de prioridade, em tempo real.**<br>
Protótipo inspirado no Protocolo de Manchester.

![Versão](https://img.shields.io/badge/vers%C3%A3o-0.1.0-1d8beb?style=for-the-badge)
![Status](https://img.shields.io/badge/status-prot%C3%B3tipo-c99a00?style=for-the-badge)
![Idioma](https://img.shields.io/badge/idioma-pt--BR-2e9e4f?style=for-the-badge)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES_Modules-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![html2pdf](https://img.shields.io/badge/PDF-html2pdf.js-D16D6A?style=flat-square)
![localStorage](https://img.shields.io/badge/dados-localStorage-000080?style=flat-square)

[Sobre](#-sobre) •
[Funcionalidades](#-funcionalidades) •
[Como usar](#-como-usar) •
[Algoritmo](#-como-o-risco-é-calculado) •
[Instalação](#-como-executar) •
[Autores](#-autores)

</div>

> [!AVISO]
> Este é um **protótipo acadêmico**. Ele **não substitui a avaliação de um profissional de saúde** e não deve ser usado para decisões clínicas reais. Em uma emergência, ligue para o **SAMU (192)**.

---

## 💡 Sobre

O **Sistema Web de Triagem** permite que o paciente informe o que está sentindo e registre seus sinais vitais. A cada alteração, o sistema recalcula uma pontuação de **0 a 10** e mostra a cor de prioridade, o tempo de referência para atendimento e uma ficha em PDF pronta para exportar.

Desenvolvido para a **XI Jornada de Iniciação Científica** do Centro Universitário São Lourenço.

<div align="center">
  <img src="./assets/images/main.png" alt="Tela principal com os dados de saúde e o nível de risco" width="90%">
</div>

## ✨ Funcionalidades

| | Recurso | O que faz |
|---|---|---|
| 👤 | **Cadastro guiado** | Nome, CPF, telefone, e-mail e data de nascimento, uma pergunta por vez |
| 📝 | **Lista de sintomas** | Mais de 100 sintomas, com busca (ignora acentos) e filtros por região do corpo |
| 🌡️ | **Temperatura** | Termômetro interativo com controle deslizante e campo numérico |
| 🩸 | **Glicose** | Considera a última refeição e se o paciente é diabético |
| 🫁 | **Saturação** | Anel de progresso que muda de cor abaixo de 90% |
| ❤️ | **Frequência cardíaca** | Coração que pulsa no ritmo dos batimentos informados |
| 💉 | **Pressão arterial** | Calcula a Pressão Arterial Média (PAM) automaticamente |
| 📈 | **Eletrocardiograma** | Seleção do último resultado, com o traçado animado |
| 🚦 | **Nível de risco** | Atualização instantânea, com cor e pulsação conforme a gravidade |
| 📄 | **Ficha em PDF** | Dados do paciente, risco, sinais vitais e sintomas |
| 📱 | **Layout responsivo** | Adaptação para computador, tablet e celular |

> [!NOTE]
> O bloco de **ciclo menstrual** já aparece no menu, mas será implementado em uma próxima versão.

### 🖼️ Galeria

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./assets/images/cadastro.png" alt="Tela de cadastro"><br>
      <sub><b>Cadastro</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="./assets/images/sintomas.png" alt="Seleção de sintomas"><br>
      <sub><b>Seleção de sintomas</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./assets/images/temperatura.png" alt="Bloco de temperatura"><br>
      <sub><b>Temperatura</b></sub>
    </td>
    <td align="center">
      <img src="./assets/images/oxigenio.png" alt="Bloco de saturação"><br>
      <sub><b>Saturação</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./assets/images/ecg.png" alt="Bloco de eletrocardiograma"><br>
      <sub><b>Eletrocardiograma</b></sub>
    </td>
    <td align="center">
      <img src="./assets/images/ficha.png" alt="Ficha de triagem em PDF"><br>
      <sub><b>Ficha em PDF</b></sub>
    </td>
  </tr>
</table>

## 🧭 Como usar

```mermaid
flowchart LR
    A([Abrir o site]) --> B{Primeiro<br>atendimento?}
    B -- Sim --> C[Cadastro]
    B -- Não --> D[Tela principal]
    C --> D
    D --> E[Sintomas e<br>sinais vitais]
    E --> F[Nível de risco<br>em tempo real]
    F --> G([Exportar PDF])
```

1. **Identifique-se.** No primeiro acesso, clique em **Sim** e preencha o cadastro. Se já houver um cadastro no navegador, a tela principal abre direto.
2. **Adicione os sintomas.** Use o botão **+**, busque pelo nome ou filtre pela região do corpo. Para retirar um sintoma, clique no **×**.
3. **Informe os sinais vitais.** Alterne entre os blocos pelos ícones do menu superior.
4. **Acompanhe o risco.** O painel é atualizado a cada alteração.
5. **Exporte a ficha.** Clique em **Exportar Formulário** para baixar o PDF.
6. **Gerencie os dados.** Em **Configurações**, você pode sair ou apagar os dados salvos.

> [!IMPORTANTE]
> Os campos começam com valores dentro da normalidade (37 °C, glicose 80, saturação 100%, 60 bpm, 110/70 e ritmo sinusal). Atualize-os antes de exportar: a ficha inclui esses valores mesmo que não tenham sido medidos.

### 🎯 Possibilidades de uso

- **Pré-triagem na sala de espera:** o paciente preenche os dados e entrega a ficha à equipe.
- **Ensino:** apoio para estudar classificação de risco e sinais vitais.
- **Pesquisa acadêmica:** base para experimentar regras de priorização e interfaces em saúde.
- **Registro pessoal:** organizar o que se está sentindo antes de uma consulta.

Todos esses cenários são demonstrativos. O uso assistencial real exigiria validação clínica.

## 🚦 Níveis de prioridade

| Cor | Risco exibido | Classificação | Tempo de atendimento | Pontuação |
|:---:|---|---|---|:---:|
| 🔵 | Nenhum | Não urgente | até 240 min | 0 a 1,9 |
| 🟢 | Baixo | Pouco urgente | até 120 min | 2,0 a 3,9 |
| 🟡 | Médio | Urgente | 50 a 60 min | 4,0 a 5,9 |
| 🟠 | Alto | Muito urgente | até 10 min | 6,0 a 7,9 |
| 🔴 | Emergência | Emergência | imediato | 8,0 a 10 |

## 🧮 Como o risco é calculado

O achado **mais grave** define a pontuação inicial. Cada um dos **demais** achados soma pontos, até o limite de 10.

| Nível | Base (se for o mais grave) | Acréscimo (se for adicional) |
|---|:---:|:---:|
| 🔵 Azul | 0 | 0 |
| 🟢 Verde | 2 | +0,4 |
| 🟡 Amarelo | 4 | +0,75 |
| 🟠 Laranja | 6 | +1,5 |
| 🔴 Vermelho | 8 | +2 |

**Exemplo:** três achados laranja somam `6 + 1,5 + 1,5 = 9`, o que eleva a classificação para 🔴 vermelho. Assim, a combinação de vários problemas pesa mais do que um só.

<details>
<summary><b>📊 Ver os limites de cada sinal vital</b></summary>

<br>

| Sinal | 🔵 Azul | 🟢 Verde | 🟡 Amarelo | 🟠 Laranja | 🔴 Vermelho |
|---|---|---|---|---|---|
| Temperatura (°C) | 36 a 37,4 | 35,1 a 35,9 ou 37,5 a 37,7 | 32 a 35 ou 37,8 a 38,4 | < 32 ou 38,5 a 39 | > 39 |
| Saturação (%) | 96 a 100 | 95 | 91 a 94 | 85 a 90 | < 85 |
| Frequência (bpm) | 60 a 100 | — | 51 a 59 ou 101 a 119 | 40 a 50 ou 120 a 140 | < 40 ou > 140 |
| PAM (mm Hg) | 70 a 100 | — | 61 a 69 ou 101 a 109 | ≥ 110 | ≤ 60 |

A PAM é calculada por `(sistólica + 2 × diastólica) / 3`, sem casas decimais. Se a diastólica for maior que a sistólica, a leitura é classificada como 🟠 laranja para ser refeita.

**Glicose (mg/dL)**

| Situação | Não diabético | Diabético |
|---|:---:|:---:|
| 🟠 Hipoglicemia grave | < 54 | < 70 |
| 🟡 Glicose baixa | 54 a 69 | 70 a 79 |
| 🟡 Alta em jejum | ≥ 100 | ≥ 130 |
| 🟡 Alta até 2 h após comer | ≥ 140 | ≥ 180 |
| 🟡 Alta sem referência de refeição | ≥ 200 | ≥ 200 |
| 🟠 Hiperglicemia grave | ≥ 250 | ≥ 250 |

**Eletrocardiograma**

| Resultado | Nível |
|---|---|
| Ritmo sinusal | 🔵 Azul |
| Bradicardia, taquicardia | 🟡 Amarelo |
| Fibrilação atrial, flutter atrial, QT prolongado | 🟠 Laranja |
| Taquicardia ventricular | 🔴 Vermelho |

</details>

## 🚀 Como executar
Experimente a demo no GitHub pages.

> [🔗 Link de Acesso](naomimoon6.github.io/triagem/)

Ou se quiser usar localmente:

O projeto não precisa de instalação de pacotes nem de build. Como usa **módulos ES** e `fetch`, ele precisa de um **servidor local**: abrir o `index.html` com duplo clique não funciona.

```bash
# Clone o repo
git clone https://github.com/NaomiMoon6/triagem.git
cd triagem

# Inicie um servidor na raiz do projeto
python -m http.server 8000
```

Depois acesse **http://localhost:8000**. Você também pode usar a extensão **Live Server** do VS Code.

> A exportação em PDF carrega o `html2pdf.js` por CDN e precisa de internet.

## 🗂️ Estrutura do projeto

```text
📦 triagem
├── index.html
├── assets/              # ícones, fontes, imagens e traçados de ECG
├── scripts/
│   ├── main.js          # ponto de entrada
│   ├── database/        # persistência e base de sintomas (JSON)
│   ├── modules/         # sinais vitais, sintomas e algoritmo de risco
│   └── views/           # telas de boas-vindas, cadastro e principal
└── styles/
    ├── index.css        # importa todas as folhas
    ├── base/            # reset, fontes e layout
    ├── blocks/          # cabeçalho, popups, painéis
    └── elements/        # estilos de cada recurso
```

## 🔒 Privacidade

Os dados do cadastro e a última triagem ficam no **`localStorage` do próprio navegador**, sem envio a um servidor. Eles **não são criptografados**, portanto use dados fictícios em demonstrações e computadores compartilhados. Para removê-los, vá em **Configurações → Deletar Dados**.

## 🛣️ Próximos passos

- [ ] Implementar o bloco de ciclo menstrual
- [ ] Validar as regras com profissionais de saúde
- [ ] Permitir mais de um paciente cadastrado

## 👩‍💻 Autores

<div align="center">

**Naomi Marra Marcondes** · **José Pedro Silvério Assis**

XI Jornada de Iniciação Científica<br>
Centro Universitário São Lourenço

<br>

Feito com 💙 para tornar a triagem mais clara.

</div>
