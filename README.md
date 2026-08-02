# Relatório de Pesquisa Técnica: Hackintosh em Hardware AMD Ryzen 5 2600 + RX 7600

Este relatório técnico aborda a viabilidade, métodos, limitações e melhores estratégias para instalar e executar o macOS em um computador com as seguintes especificações:
*   **CPU:** AMD Ryzen 5 2600 (Arquitetura Zen+ / Codinome Pinnacle Ridge, 6 Cores / 12 Threads)
*   **GPU:** AMD Radeon RX 7600 (Arquitetura RDNA 3 / Core Navi 33, 8 GB VRAM)
*   **RAM:** 16 GB DDR4

---

## 1. Compatibilidade da GPU AMD Radeon RX 7600
*   **Status de Compatibilidade:** **Incompatível de forma nativa** (Sem suporte a aceleração gráfica por hardware).
*   **Explicação Técnica:** A RX 7600 é baseada na arquitetura **RDNA 3 (Navi 3x)**. Como a Apple fez a transição completa de suas máquinas para o Apple Silicon (processadores M1/M2/M3/M4) e removeu o suporte a novas GPUs dedicadas de terceiros nos seus drivers nativos, nenhuma placa de vídeo RDNA 3 é suportada pelo macOS. A última arquitetura de GPUs AMD suportada nativamente é a RDNA 2 (Navi 21, como a RX 6800, RX 6800 XT, RX 6900 XT, e Navi 23, como a RX 6600 e RX 6600 XT).
*   **Nível de Confiança:** **Alto**
*   **Fontes:**
    *   [Dortania AMD GPU Buyers Guide - Modern GPUs](https://dortania.github.io/GPU-Buyers-Guide/modern-gpus/amd-gpu.html#unsupported-amd-gpus) (Seção "Unsupported AMD GPUs - Navi 3x series")
    *   [Reddit r/hackintosh - Is RX 7600 supported?](https://www.reddit.com/r/hackintosh/comments/15pvb14/is_rx_7600_supported/)

---

## 2. Compatibilidade do CPU Ryzen 5 2600 e Patches AMD Necessários
*   **Status de Compatibilidade:** **Totalmente Compatível de forma nativa** (com aplicação de patches de kernel).
*   **Explicação Técnica:** O Ryzen 5 2600 pertence à arquitetura Zen+ (família 17h da AMD). Ele é plenamente compatível com o macOS por meio de patches de kernel binários desenvolvidos pela comunidade AMD-OSX. Como os processadores AMD não possuem certas instruções proprietárias da Intel (como as de gerenciamento de energia da Intel e suporte de 32-bits legado em versões antigas), esses patches adaptam o kernel do macOS para rodar estavelmente em processadores AMD Ryzen.
*   **Patches Requeridos (OpenCore `Kernel -> Patch`):**
    *   É obrigatório utilizar os patches atualizados do repositório oficial **AMD_Vanilla**.
    *   **CPUID Core Count Patch:** É necessário configurar o número de núcleos físicos nas diretivas denominadas `algrey - Force cpuid_cores_per_package` no arquivo `config.plist`. Para o Ryzen 5 2600 (que possui **6 núcleos físicos**), o valor hexadecimal a ser inserido na substituição (`Replace`) é `06`.
        *   `B8 00 0000 0000 -> B8 06 0000 0000`
        *   `BA 00 0000 0000 -> BA 06 0000 0000`
        *   `BA 00 0000 0090 -> BA 06 0000 0090`
        *   `BA 00 0000 00 -> BA 06 0000 00`
*   **Nível de Confiança:** **Alto**
*   **Fontes:**
    *   [Dortania OpenCore Install Guide - AMD Zen Config](https://dortania.github.io/OpenCore-Install-Guide/AMD/zen.html)
    *   [GitHub - AMD-OSX/AMD_Vanilla](https://github.com/AMD-OSX/AMD_Vanilla)

---

## 3. Versões do macOS que podem funcionar
### A. Instalação "Bare Metal" (Direta no Hardware - Sem Aceleração de Vídeo)
Caso opte por instalar o macOS diretamente no hardware (Bare Metal), as versões suportadas são:
*   **macOS Monterey (12.x), Ventura (13.x), Sonoma (14.x) e Sequoia (15.x):** Podem ser instaladas e inicializadas com sucesso.
*   **Atenção Crítica:** Sem aceleração gráfica (QE/CI), o sistema será extremamente lento, apresentando travamentos visuais na renderização da interface, impossibilidade de rodar softwares gráficos, sem suporte a múltiplos monitores adequadamente e com alto uso de CPU por renderização de software (VRAM travada em 7 MB ou 31 MB fictícios).
*   **Requisitos de CPU:** O macOS Ventura (13) e versões mais recentes exigem suporte às instruções **AVX2**, o qual o Ryzen 5 2600 possui nativamente.

### B. Instalação via Virtualização (Proxmox VE / KVM) com "GPU Passthrough"
*   **Viabilidade:** A RX 7600 **não funcionará** com aceleração em nenhuma versão do macOS, mesmo dentro de uma máquina virtual, porque o macOS em si não possui os drivers de renderização para a arquitetura RDNA 3 (Navi 33).
*   **Contudo**, o processador Ryzen 5 2600 suporta virtualização (SVM/IOMMU) de forma excelente. É possível criar uma máquina virtual executando qualquer versão do macOS (do High Sierra ao Sequoia 15.x) utilizando renderização de tela básica via VNC/Spice ou redirecionando outra GPU compatível.

*   **Nível de Confiança:** **Alto**
*   **Fontes:**
    *   [Dortania Hardware Limitations Guide - AVX2 Requirements](https://dortania.github.io/OpenCore-Install-Guide/macos-limits.html#gpu-support)
    *   [GitHub - mikigal/ryzen-hackintosh](https://github.com/mikigal/ryzen-hackintosh)

---

## 4. Métodos Possíveis de Instalação
### A. OpenCore (Altamente Recomendado)
*   **Status:** Único método moderno e viável.
*   **Justificativa:** É o bootloader padrão da comunidade atualmente. Possui suporte nativo para decodificar ACPI, injetar kexts perfeitamente, aplicar patches de kernel dinamicamente para CPUs AMD e possui excelente documentação.

### B. Clover (Desaconselhado / Obsoleto)
*   **Status:** Totalmente obsoleto para sistemas AMD Ryzen modernos.
*   **Justificativa:** O Clover não recebe atualizações consistentes para arquiteturas de processadores AMD modernas como os patches do OpenCore recebem. Tentar utilizá-lo causará instabilidade, dores de cabeça e falta de suporte da comunidade.

### C. Distribuições Prontas (Ex: Niresh, Olarila)
*   **Status:** **Fortemente desaconselhado.**
*   **Justificativa:** Modificam arquivos essenciais do sistema de forma desconhecida, o que compromete a segurança, dificulta as atualizações e impossibilita o diagnóstico preciso de problemas pós-instalação.

*   **Nível de Confiança:** **Alto**
*   **Fontes:**
    *   [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/)
    *   Fórum AMD-OSX e r/hackintosh (regras rígidas contra o uso de distros).

---

## 5. Configurações Recomendadas de BIOS
Para garantir o correto carregamento do OpenCore e do macOS no processador Ryzen, configure a placa-mãe AM4 conforme abaixo:

### Opções a DESATIVAR (Disable):
1.  **Fast Boot** (Evita que o macOS ignore a detecção de certos hardwares na inicialização).
2.  **Secure Boot** (O OpenCore não inicializa por padrão se estiver ativado, a menos que chaves personalizadas sejam criadas).
3.  **Serial/COM Port** e **Parallel Port** (Causa conflitos de superI/O e kernel panic).
4.  **CSM (Compatibility Support Module)** (Deve estar desativado para garantir que o UEFI puro seja usado. CSM ativado causa travamento visual `gIO` na inicialização da GPU).
5.  **IOMMU** (Pode ser mantido ativado se você usar virtualização/Proxmox, mas para instalação Bare Metal pura, desativar pode evitar problemas em placas-mãe específicas; o recomendado na maioria das vezes é ativar apenas se usar virtualização de rede/PCI).

### Opções a ATIVAR (Enable):
1.  **Above 4G Decoding** (Essencial para evitar problemas de alocação de memória PCI. Se ativado, remova a flag `npci=0x2000` do OpenCore).
2.  **EHCI/XHCI Hand-off** (Permite que o macOS gerencie o controlador USB).
3.  **SVM Mode (Secure Virtual Machine)** (Virtualização AMD, obrigatório se for rodar VMs ou se o Proxmox for utilizado).
4.  **SATA Mode:** **AHCI** (Obrigatório para que o macOS reconheça os SSDs/HDDs SATA).

*   **Nível de Confiança:** **Alto**
*   **Fontes:**
    *   [Dortania OpenCore Install Guide - AMD BIOS Settings](https://dortania.github.io/OpenCore-Install-Guide/AMD/zen.html#amd-bios-settings)
    *   [GitHub - mikigal/ryzen-hackintosh - BIOS Settings](https://github.com/mikigal/ryzen-hackintosh#bios-settings)

---

## 6. Kexts Obrigatórias e Opcionais
As kexts (kernel extensions) necessárias para este hardware são:

### Obrigatórias:
1.  **Lilu.kext** (A kext "mãe" que gerencia o patching de processos e APIs do macOS. Obrigatória para quase todas as outras kexts funcionarem).
2.  **VirtualSMC.kext** (Emula o chip SMC oficial da Apple. Sem ela, o macOS recusa-se a inicializar).
3.  **WhateverGreen.kext** (Gerencia os patches gráficos. No entanto, ela **não** adicionará aceleração à RX 7600, pois não existem drivers RDNA 3 no macOS. Ela serve apenas para auxiliar no display out sem aceleração).
4.  **AppleALC.kext** (Habilita áudio de alta definição nativo baseado no codec da sua placa-mãe).
5.  **Kext de Rede (Ethernet):**
    *   **RealtekRTL8111.kext** (Se sua placa-mãe AM4 tiver controladora Realtek RTL8111/8168 - extremamente comum).
    *   **LucyRTL8125Ethernet.kext** (Se possuir rede Realtek 2.5GbE).
    *   **IntelMausi.kext** ou **SmallTreeIntel82576.kext** (Dependendo de sua placa-mãe usar chip Intel).

### Opcionais / Recomendadas para AMD:
1.  **AMDRyzenCPUPowerManagement.kext** junto com **SMCAMDProcessor.kext** (Habilita o gerenciamento de energia do processador Ryzen e permite monitorar a temperatura e frequências através de ferramentas como o HWMonitor). *Nota:* Se causar travamentos ou Kernel Panics na sua placa-mãe, desative-as.
2.  **AppleMCEReporterDisabler.kext** (Essencial em macOS Catalina e mais recentes rodando em CPUs AMD Dual-Socket ou Ryzen modernos para evitar kernel panic gerado pelo reportador de erros de máquina oficial da Apple).

*   **Nível de Confiança:** **Alto**
*   **Fontes:**
    *   [Dortania OpenCore Install Guide - Kexts](https://dortania.github.io/OpenCore-Install-Guide/ktext.html)
    *   [GitHub - trulyspinach/SMCAMDProcessor](https://github.com/trulyspinach/SMCAMDProcessor)

---

## 7. Drivers, Patches e SSDTs Necessários
### Drivers UEFI (`OC/Drivers`):
1.  **OpenRuntime.efi** (Obrigatório, lida com serviços de tempo de execução NVRAM, gerenciamento de memória, etc.).
2.  **HfsPlus.efi** (Obrigatório para que o OpenCore consiga ler partições formatadas em HFS+, comuns no instalador do macOS).

### SSDTs Necessários (`OC/ACPI`):
As tabelas ACPI customizadas recomendadas para AMD Ryzen (Placas-mãe AM4) são:
1.  **SSDT-EC-USBX-AMD.aml** (Cria um dispositivo "Embedded Controller" fictício necessário para que o macOS inicialize e define os limites de energia corretos para as portas USB).
2.  **SSDT-CPUR.aml** (Necessário especificamente para placas-mãe com chipsets mais recentes como **B550, A520 e algumas X570**, para injetar os dispositivos de CPU corretos. Para placas B450 ou X470, geralmente não é necessário, mas não causa danos se for utilizado).

*   **Nível de Confiança:** **Alto**
*   **Fontes:**
    *   [Dortania OpenCore Install Guide - ACPI Requirements](https://dortania.github.io/OpenCore-Install-Guide/AMD/zen.html#acpi)

---

## 8. Limitações Conhecidas da RX 7600
*   **Total Ausência de Aceleração Gráfica 2D/3D (QE/CI):** O macOS usará o driver VESA básico (`framebuffer` básico).
*   **VRAM Limitada a 7MB / 31MB:** O macOS não conseguirá ler os 8 GB de memória da placa.
*   **Bugs de Exibição:** Janelas piscando, artefatos visuais, impossibilidade de transparências no sistema e lentidão generalizada no Finder.
*   **Apenas Uma Saída de Vídeo:** Múltiplos monitores não funcionarão de forma estendida ou apresentarão bugs severos.
*   **Aceleração de Vídeo por Hardware Nula:** Codificação/Decodificação de vídeos (H.264, HEVC) via GPU não funcionará, sobrecarregando o processador.

*   **Nível de Confiança:** **Alto**
*   **Fontes:**
    *   [Dortania - Modern GPUs Buyers Guide](https://dortania.github.io/GPU-Buyers-Guide/modern-gpus/amd-gpu.html#unsupported-amd-gpus)

---

## 9. Recursos que Podem Não Funcionar
Devido à combinação da CPU AMD com a GPU incompatível, as limitações de recursos são drásticas:

| Recurso | Status de Funcionamento | Causa / Explicação | Nível de Confiança |
| :--- | :--- | :--- | :--- |
| **Aceleração Gráfica (QE/CI)** | ❌ **Não Funciona** | Arquitetura RDNA 3 (Navi 33) sem suporte a drivers no macOS. | Alto |
| **DRM (Netflix, Apple TV+)** | ❌ **Não Funciona** | Exige aceleração gráfica funcional e decodificadores de hardware. | Alto |
| **AirDrop & Sidecar** | ❌ **Não Funciona** | Além de exigir placa Broadcom de rede compatível, o Sidecar exige encoders/decodificadores de vídeo integrados da GPU, que estarão ausentes. | Alto |
| **Sleep/Wake (Suspender)** | ⚠️ **Instável / Não Funciona** | Em CPUs AMD, o processo de suspensão costuma falhar se o mapeamento USB não estiver perfeito ou se a GPU não suportar estados de energia nativos. | Médio |
| **Áudio Integrado (Realtek)** |  **Funciona** | Com a injeção correta de layout ID através da `AppleALC.kext` (ex: `alcid=1`). | Alto |
| **Áudio via HDMI / DP** | ❌ **Não Funciona** | Como a GPU RX 7600 roda em modo VESA básico, o áudio digital pelas portas HDMI/DisplayPort não será transmitido de maneira estável ou nativa. | Alto |
| **Mapeamento USB** |  **Funciona** | Necessário mapear utilizando a ferramenta `USBToolBox` do Windows antes da instalação. | Alto |

*   **Fontes:**
    *   [Dortania - OpenCore Post-Install Sleep Issues](https://dortania.github.io/OpenCore-Post-Install/universal/sleep.html)
    *   [Fórum macOS86 - AMD Audio and DRM Status](https://github.com/mikigal/ryzen-hackintosh#pat-patch)

---

## 10. Casos de Sucesso Encontrados na Internet
Não existem casos de sucesso de Hackintosh Bare Metal funcional (com aceleração de vídeo) utilizando a RX 7600.
No entanto, existem diversos casos de sucesso com hardware similar utilizando GPUs suportadas:
*   **Exemplo 1 (Ryzen 5 2600 + RX 580):** Executando com sucesso o macOS Sonoma 14.x e o macOS Sequoia 15.x utilizando OpenCore 0.9.9/1.0.x. Nesses casos, a aceleração de vídeo funciona perfeitamente (Polaris é suportada nativamente até Sonoma, e com patch do OCLP no Sequoia).
*   **Exemplo 2 (Ryzen 5 2600 + RX 6600):** Excelente estabilidade em macOS Sonoma/Sequoia sem necessidade de patches de GPU, com todas as funções 3D e renderização nativas funcionais por conta do suporte nativo à arquitetura Navi 23.

*   **Nível de Confiança:** **Alto**
*   **Fontes:**
    *   [Reddit - Success, Ryzen 5 2600 + RX 580, macOS Sonoma OC 0.9.9](https://www.reddit.com/r/hackintosh/comments/1c81mmu/success_ryzen_5_2600_rx_580_macos_sonoma_oc_099/)
    *   [Reddit - macOS Sequoia on Ryzen 5 2600 and RX580](https://www.reddit.com/r/hackintosh/comments/1ht12g6/macos_sequoia_on_ryzen_5_2600_and_rx580/)

---

## 11. Repositórios do GitHub Relevantes
*   **[GitHub - mikigal/ryzen-hackintosh](https://github.com/mikigal/ryzen-hackintosh):** Um dos repositórios mais completos contendo templates de EFI atualizados para processadores AMD Ryzen usando OpenCore (atualmente atualizado com suporte até o macOS Sequoia).
*   **[GitHub - AMD-OSX/AMD_Vanilla](https://github.com/AMD-OSX/AMD_Vanilla):** O repositório centralizado contendo todos os patches binários de kernel necessários para processadores AMD no OpenCore.
*   **[GitHub - thenickdude/KVM-Opencore](https://github.com/thenickdude/KVM-Opencore):** Código fonte e ISOs prontas do OpenCore otimizadas para rodar o macOS virtualizado via Proxmox e QEMU.

*   **Nível de Confiança:** **Alto**

---

## 12. Guias Passo a Passo Considerados Mais Confiáveis
1.  **[Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/):** O guia "bíblia" definitivo mantido pela comunidade para instalação Bare Metal. Seguir a seção dedicada a "AMD Zen and Threadripper" é obrigatório.
2.  **[Nicholas Sherlock Proxmox Hackintosh Guide](https://www.nicksherlock.com/):** O guia mais prestigiado do mundo para configurar uma máquina virtual com macOS no Proxmox de forma otimizada.
3.  **[Dortania GPU Buyers Guide](https://dortania.github.io/GPU-Buyers-Guide/):** Essencial para entender quais placas de vídeo comprar/substituir para compatibilidade de hardware nativa.

*   **Nível de Confiança:** **Alto**

---

## 13. Problemas Frequentes e Suas Soluções

1.  **Problema: Travamento na maçã com barra de carregamento travada no início (`gIO` ou `Stuck on [EB|#LOG:EXITBS:START]`).**
    *   *Causa:* CSM (Compatibility Support Module) ativado na BIOS ou ausência de patches de kernel AMD correspondentes à versão correta do macOS.
    *   *Solução:* Desativar CSM na BIOS e revisar se os patches do `AMD_Vanilla` estão ativos e com o número correto de cores (`06` no seu caso).
2.  **Problema: Portas USB param de funcionar no instalador.**
    *   *Causa:* Falta de mapeamento USB no macOS (o limite de portas do macOS quebra a comunicação em chipsets AMD).
    *   *Solução:* Mapear as portas USB a partir do Windows utilizando o `USBToolBox` criando a kext `UTBMap.kext` e injetando-a junto com a `USBToolBox.kext`.
3.  **Problema: Adobe Photoshop, Premiere ou Illustrator fechando sozinhos ao abrir.**
    *   *Causa:* Os softwares da Adobe utilizam a biblioteca matemática MKL da Intel. Como a CPU é AMD, ela não responde às instruções proprietárias e o programa sofre crash instantâneo.
    *   *Solução:* Aplicar os scripts de patch desenvolvidos pela comunidade AMD (como o `adobe_patch.sh` disponível no repositório `mikigal/ryzen-hackintosh`).

*   **Nível de Confiança:** **Alto**
*   **Fontes:**
    *   [Dortania - OpenCore Install Guide Troubleshooting](https://dortania.github.io/OpenCore-Install-Guide/troubleshooting/troubleshooting.html)
    *   [Fórum macOS86 - Adobe Patches for AMD](https://github.com/mikigal/ryzen-hackintosh#mkl-and-intel-fast-memset-patch)

---

## 14. Melhor Configuração Recomendada Atualmente para esse Hardware
Como a RX 7600 não suporta aceleração 3D, a melhor estratégia recomendada atualmente é:

1.  **Utilizar o Bootloader OpenCore 1.0.x** (Versão mais estável).
2.  **Utilizar o SMBIOS `MacPro7,1` ou `iMacPro1,1`** (Estes SMBIOSes são os mais indicados para computadores de mesa AMD sem gráficos integrados ativos).
3.  **Aplicar os Patches de Kernel AMD Vanilla** configurados com `06` hexadecimal de núcleos físicos para o Ryzen 5 2600.
4.  **Mapear as portas USB** previamente via Windows usando `USBToolBox`.
5.  **Utilizar SSDT-EC-USBX-AMD.aml** e **SSDT-CPUR.aml** (Para garantir a estabilidade do ACPI).

*   **Nível de Confiança:** **Alto**
*   **Fontes:**
    *   [Dortania - AMD Zen Customization Guide](https://dortania.github.io/OpenCore-Install-Guide/AMD/zen.html)

---

## 15. Diferenças Entre Utilizar Versões Recentes e Antigas do macOS
*   **Versões Recentes (macOS Sonoma 14 / Sequoia 15):** Possuem os recursos de produtividade mais recentes, compatibilidade completa com as últimas versões do Xcode e aplicativos modernos. Contudo, as barreiras de instruções exigem patches mais profundos (ex: Sequoia mudou partes do kernel que exigem patches específicos de PAT de GPU AMD para o correto funcionamento).
*   **Versões Antigas (macOS Monterey 12 / Big Sur 11):** São mais leves e estáveis para processadores mais antigos como o Ryzen 5 2600. Contudo, em breve perderão compatibilidade com os novos aplicativos do ecossistema Apple.
*   *Nota Importante:* Nenhuma dessas versões concederá suporte à RX 7600 de forma nativa.

*   **Nível de Confiança:** **Alto**
*   **Fontes:**
    *   [Dortania - Modern AMD GPU Compatibility and macOS Drops](https://dortania.github.io/GPU-Buyers-Guide/modern-gpus/amd-gpu.html)

---

## 16. Possíveis Alternativas caso a RX 7600 Apresente Incompatibilidades
Como a RX 7600 **irá apresentar** incompatibilidade total com aceleração gráfica, você tem as seguintes opções de contorno:

### Opção A: Substituir a GPU (Melhor Alternativa para Bare Metal Nativo)
Venda ou troque a RX 7600 por uma GPU AMD suportada nativamente:
*   **AMD Radeon RX 6600 ou RX 6600 XT** (Arquitetura RDNA 2, Navi 23). É uma placa de performance próxima, consome menos energia, e é **100% suportada nativamente** do macOS Monterey ao Sequoia.
*   **AMD Radeon RX 580 8GB** (Arquitetura Polaris 20, Ellesmere - certifique-se de evitar modelos de 2048SP não modificados). É uma placa mais barata e antiga, mas tem suporte excelente de aceleração (exige patches de root via OpenCore Legacy Patcher a partir do macOS Sequoia).

### Opção B: Adicionar uma GPU Secundária barata apenas para o macOS
Se você tem espaço no gabinete e slots PCI Express na placa-mãe, mantenha a RX 7600 para jogar no Windows e instale uma segunda GPU barata compatível apenas para o macOS:
*   **AMD Radeon RX 550 ou RX 560 (2GB / 4GB)** ou **Radeon Pro WX 2100/3100** (que podem ser adquiridas de forma barata no mercado de usados).
*   No OpenCore, você pode desativar a RX 7600 usando as propriedades de dispositivo (`DeviceProperties`) ou um patch SSDT para o macOS ignorá-la totalmente e iniciar apenas pela GPU compatível.

### Opção C: Rodar macOS Virtualizado via Proxmox VE / KVM
Se você tiver um segundo monitor conectado via renderização virtual, ou se usar o macOS de forma remota (via VNC, NoMachine ou Sunshine/Moonlight rodando por software), você pode criar um servidor Proxmox VE no seu hardware.
*   O macOS funcionará virtualizado estavelmente com o CPU Ryzen 5 2600.
*   No entanto, a RX 7600 continuará não sendo utilizável para aceleração dentro do macOS VM, embora possa ser usada para outras VMs de Windows/Linux do servidor.

---

## Recomendação Prática e Estratégia de Instalação

### A Escolha: **Substituição da GPU por uma RX 6600 / RX 6600 XT ou Aquisição de uma GPU Secundária.**

#### Justificativa da Escolha:
Tentar rodar o macOS com a RX 7600 diretamente (Bare Metal) ou virtualizado sem aceleração de hardware 3D (QE/CI) trará uma **péssima experiência de uso**. O macOS moderno é fortemente dependente da aceleração de GPU baseada na API Metal. Sem ela, tarefas básicas como rolar uma página web, assistir a um vídeo ou arrastar uma janela causam uso massivo de CPU, lentidão intolerável e crashes de aplicativos modernos.

Como seu processador (Ryzen 5 2600) é plenamente compatível e muito capaz de rodar as últimas versões do macOS (como o Sonoma 14 ou Sequoia 15) com excelente estabilidade através do OpenCore, o único obstáculo real para o seu Hackintosh perfeito é a GPU RDNA 3.

**Estratégia Recomendada de Ação:**
1.  **Se você deseja o Hackintosh como seu sistema diário estável:** Troque a sua RX 7600 por uma **RX 6600 / RX 6600 XT**. Elas funcionam perfeitamente "out of the box" com as Kexts Lilu e WhateverGreen e a flag `agdpmod=pikera`.
2.  **Se você quer manter a RX 7600 para jogos pesados no Windows/Linux:** Adquira uma placa de vídeo de baixo custo suportada (como uma **RX 560** ou **Radeon Pro WX 3100**) e coloque-a em um slot PCIe secundário. Configure o OpenCore para desativar a RX 7600 no macOS e desfrute de um sistema Dual-Boot estável e com aceleração gráfica total.
