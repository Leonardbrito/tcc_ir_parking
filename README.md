<div align="center">

<img src="figuras/logo_ifce.png" alt="Logo do IFCE" width="80">

# 🅿️ IR Parking

**Sistema inteligente de vagas de estacionamento com sensores infravermelhos e monitoramento web em tempo real**

![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![FreeRTOS](https://img.shields.io/badge/FreeRTOS-3A8E3A?style=for-the-badge)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white)

Trabalho de Conclusão de Curso · Engenharia de Computação · IFCE Campus Fortaleza

[📄 **Ler a monografia (PDF)**](main.pdf)

<br>

<img src="figuras/fig47.jpg" alt="Dois protótipos conectados ao dashboard, um deles detectando presença" width="650">

</div>

---

## 📑 Sumário

- [Sobre o projeto](#-sobre-o-projeto)
- [Arquitetura](#-arquitetura)
- [Hardware](#-hardware)
- [Firmware](#-firmware)
- [Sistema web](#-sistema-web)
- [Resultados](#-resultados)
- [Trabalhos futuros](#-trabalhos-futuros)
- [Como compilar a monografia](#-como-compilar-a-monografia)
- [Autores](#-autores)

---

## 💡 Sobre o projeto

Soluções de automação de estacionamento baseadas em sensores ultrassônicos ou câmeras costumam ter alto custo e exigir manutenção frequente. O **IR Parking** propõe uma alternativa: detectar veículos pela **reflexão de luz infravermelha**.

Cada vaga recebe um dispositivo que:

- 🔦 emite um sinal infravermelho e verifica se ele é refletido por um veículo;
- 🟢🔴 indica o estado da vaga em um LED RGB (verde para livre, vermelho para ocupada);
- 🔗 comunica-se com os demais por um barramento **RS485**;
- 🌐 tem seu estado exibido em um **dashboard web** em tempo real.

> [!NOTE]
> Este repositório contém a **monografia** do projeto, escrita em LaTeX.

---

## 🏗 Arquitetura

O sistema segue o modelo **controlador-trabalhador**: apenas o controlador de borda precisa se conectar à rede.

```mermaid
flowchart LR
    T["🅿️ Trabalhadores<br/>sensor IR + LED RGB"] <-->|RS485| C["📡 Controlador de borda<br/>ESP32"]
    C <-->|"CoAP via Wi-Fi"| S["🖥️ Servidor<br/>Node.js"]
    S <-->|"HTTP / WebSocket"| D["📊 Dashboard<br/>Next.js"]
```

<div align="center">
<img src="figuras/fig01.png" alt="Fluxograma do sistema" width="800">
</div>

---

## 🔧 Hardware

| Componente | Função |
|---|---|
| ESP32 DevKit V1 (ESP-WROOM-32) | Microcontrolador |
| TSOP4838 | Receptor infravermelho (38 kHz) |
| 3 × TSAL6200 | LEDs emissores infravermelhos (940 nm) |
| LED RGB (ânodo comum) | Indicação visual da vaga |
| SN75176A | Transceptor RS485 |
| Conectores RJ45 | Dados e alimentação (5 V) |

A PCI foi projetada no **Altium Designer** e fabricada em uma fresadora LPKF ProtoMat C30. A case foi modelada no **Autodesk Fusion** e impressa em PLA.

<div align="center">

| Modelo 3D | Placa montada | Produto final |
|:---:|:---:|:---:|
| <img src="figuras/fig24.png" alt="Visão expandida da case" width="220"> | <img src="figuras/fig23b.jpg" alt="Placa montada com o ESP32" width="250"> | <img src="figuras/fig26.jpg" alt="Case impressa com a PCI" width="270"> |

</div>

---

## ⚙ Firmware

Desenvolvido com **ESP-IDF** e **FreeRTOS** na IDE PlatformIO, em módulos independentes: LED RGB, memória não volátil (NVS), sensor infravermelho, Wi-Fi, servidor CoAP e comunicação RS485.

### Como a detecção funciona

1. O dispositivo transmite **100 caracteres `U`** por infravermelho (UART a 2000 baud, portadora de 38 kHz).
2. A reflexão é válida se a quantidade recebida atinge a **taxa de acerto** configurada (por exemplo, 20%).
3. Após **5 reflexões válidas consecutivas**, a vaga é marcada como **ocupada**. Uma reflexão inválida reduz o contador em um.
4. Após **5 segundos** sem detecção válida, a vaga volta a ficar **livre**.

### Conectividade

- Tenta reconectar à última rede conhecida; sem sucesso, abre um **Access Point** para configuração.
- Anuncia o serviço `_irparking._udp` via **mDNS**, sem necessidade de IP fixo.

### API CoAP

| Endpoint | Método | Descrição |
|---|---|---|
| `/config` | `POST` | Configura o Wi-Fi |
| `/duty_cycle` | `GET` | Consulta a potência do emissor |
| `/duty_cycle` | `POST` | Define a potência do emissor (0 a 100) |
| `/hit_percentage` | `GET` | Consulta a taxa de acerto |
| `/hit_percentage` | `POST` | Define a taxa de acerto (0 a 100) |
| `/state` | `GET` (Observe) | Estado de todos os dispositivos |

### Protocolo RS485

Mensagens de 6 bytes em modo *half-duplex*:

| Header | Remetente | Destinatário | Comando | Payload | Footer |
|:---:|:---:|:---:|:---:|:---:|:---:|
| `0xBE` | ID | ID | `0x00`–`0x04` | dado | `0xED` |

| Comando | Ação |
|:---:|---|
| `0x00` | Solicitar o estado da vaga |
| `0x01` | Solicitar a potência do emissor |
| `0x02` | Definir a potência do emissor |
| `0x03` | Solicitar a taxa de acerto |
| `0x04` | Definir a taxa de acerto |

---

## 🌐 Sistema web

Construído com **Next.js**, **Tailwind CSS** e **Node.js**. O servidor converte requisições HTTP em CoAP e envia as atualizações ao navegador por WebSocket.

| Rota | Tela |
|---|---|
| `/` | Configuração da rede Wi-Fi |
| `/parking` | Estado das vagas em tempo real |
| `/parking/[id]` | Ajuste de *duty cycle* e taxa de acerto |
| `/about_us` | Sobre a equipe |

<div align="center">

| Configuração | Estado das vagas |
|:---:|:---:|
| <img src="figuras/fig38.png" alt="Tela de configuração Wi-Fi" width="400"> | <img src="figuras/fig39.png" alt="Tela de estado das vagas" width="400"> |

</div>

---

## 📈 Resultados

Alcance medido no protótipo em protoboard, com *duty cycle* de 50%:

| Superfície | Alcance máximo aproximado |
|---|:---:|
| ⬜ Anteparo claro | **313 cm** |
| ⬛ Anteparo escuro | **210 cm** |

<div align="center">
<img src="figuras/fig12.png" alt="Gráfico de reflexão nas duas cartolinas" width="600">
</div>

Os testes com dois protótipos em PCI confirmaram a comunicação via RS485, a descoberta do controlador por mDNS e a atualização das vagas em tempo real no dashboard.

---

## 🚀 Trabalhos futuros

- [ ] Substituir o módulo de desenvolvimento pelo microcontrolador soldado na placa
- [ ] Criar PCIs específicas para controlador e trabalhador
- [ ] Adicionar conexão Ethernet
- [ ] Revisar o circuito RS485 (queda de tensão no pino RX)
- [ ] Implementar login e perfis de usuário
- [ ] Identificar a localização das vagas em um mapa interativo

---

## 📚 Como compilar a monografia

### Overleaf

Envie o projeto compactado (`.zip`) e selecione o compilador **pdfLaTeX**.

### Localmente

É necessário ter o TeX Live com o `abntex2`. No Ubuntu:

```bash
sudo apt install latexmk texlive-publishers texlive-latex-extra texlive-lang-portuguese texlive-fonts-recommended
```

Depois, na raiz do repositório:

```bash
latexmk -pdf main.tex
```

### Estrutura do repositório

```
.
├── main.tex          # documento principal
├── main.pdf          # monografia compilada
├── referencias.bib   # referências (abntex2-alf)
└── figuras/          # figuras do trabalho e logo do IFCE
```

---

## 👥 Autores

- **Antonio Leonardo Brito de Souza**
- **Paulo Victor Cosmo Batista**
- **Yuri Mateus Santiago**

**Orientador:** Prof. Me. Anaxágoras Maia Girão

**Banca examinadora:** Prof. Dr. João Batista Bezerra Frota e Prof. Dr. Joacillo Luz Dantas

## 🙏 Agradecimentos

Ao **Instituto Federal de Educação, Ciência e Tecnologia do Ceará (IFCE)** e ao **Instituto Iracema de Pesquisa e Inovação**, pelos recursos e pelo suporte técnico.

---

<div align="center">

Feito no IFCE Campus Fortaleza 🌵

</div>
