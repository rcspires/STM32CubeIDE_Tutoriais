# 📘 Guia de Uso do STM32CubeIDE

Este repositório contém um guia passo a passo para instalar, configurar e utilizar o **STM32CubeIDE** e ferramentas associadas (CubeMX e Debugger).  
O material foi desenvolvido com foco **didático**, servindo como apoio para iniciantes e também para quem deseja organizar um fluxo de trabalho com microcontroladores STM32.

---

## 📑 Índice
1. [Criando uma conta ST](#-criando-uma-conta-st)  
2. [Instalando o CubeIDE](#-instalando-o-cubeide)  
3. [Criando um novo projeto](#-criando-um-novo-projeto)  
4. [Configurando o Build](#-configurando-o-build)  
5. [Configurando e compilando o projeto](#-configurando-e-compilando-o-projeto)  
6. [Instalando o CubeProgrammer](#-instalando-o-cubeprogrammer)  
7. [Atualizando o ST-Link](#-atualizando-o-st-link)  
8. [Usando o CubeProgrammer](#-usando-o-cubeprogrammer)  
9. [Usando o Debugger](#-usando-o-debugger)  
10. [Debugger com gráfico](#-debugger-com-gráfico)  

---

## 🔑 Criando uma conta ST
Para instalar o CubeIDE, CubeMX e outros softwares da ST, é necessário ter uma conta no site oficial:  

1. Acesse [STMicroelectronics](https://www.st.com/content/st_com/en.html).
<br><br>
<img width="886" height="471" alt="image" src="https://github.com/user-attachments/assets/18936924-4ca5-4a0b-a36a-919a715cc1f7"/>
<br><br>

2. Clique no ícone de perfil (canto superior direito).  
<br>
<img width="886" height="471" alt="image" src="https://github.com/user-attachments/assets/cc931f35-23b2-430d-bd75-0fb88248a9b2"/>  
<br><br>

4. Clique em **Create Account**.  
5. Preencha os dados, aceite os termos e registre-se.  
6. Valide o e-mail e configure a senha.  

---

## 💻 Instalando o CubeIDE
1. Entre na sua conta ST.  
2. Busque por **CubeIDE**.  
3. Clique em **STM32CubeIDE**.  
4. Vá até **Get Software** e baixe a versão desejada (latest ou específica).  
5. Extraia os arquivos e rode o instalador.  
6. Finalize a instalação.  

---

## 🛠 Criando um novo projeto
1. Abra o **STM32CubeIDE** e selecione o `workspace`.  
2. Vá em **File -> New -> STM32 Project**.  
3. Em *Commercial Part Number*, digite o microcontrolador (ex: STM32F103RB).  
4. Selecione a placa (ex: **NUCLEO-F103RB**).  
5. Defina um nome para o projeto e clique em **Finish**.  
6. Aceite abrir a perspectiva associada.  
7. Os arquivos do projeto serão criados no `workspace`.  

💡 **Dica**: nomeie o projeto incluindo a placa/MCU e a data.  

---

## ⚙️ Configurando o Build
1. Vá em **Project -> Properties**.  
2. Em **C/C++ Build -> Settings -> Tool Settings -> MCU Settings**, marque:  
   - ✅ *Use float with printf*  
3. Em **MCU Post build outputs**, marque:  
   - ✅ *Convert to binary file*  
   - ✅ *Convert to Intel Hex file*  
4. Em **Build Steps -> Post-build steps**, adicione:  
   ```bash
   arm-none-eabi-objcopy -O ihex ${ProjName}.elf ${ProjName}.hex
