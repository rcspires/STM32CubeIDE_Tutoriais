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
Para instalar o CubeIDE, CubeMX e outros softwares da ST, é necessário ter uma conta no site oficial:<br><br>

1. Acesse [STMicroelectronics](https://www.st.com/content/st_com/en.html).<br><br>
<img width="886" height="471" alt="image" src="https://github.com/user-attachments/assets/18936924-4ca5-4a0b-a36a-919a715cc1f7"/><br><br>

2. Clique no ícone de perfil (canto superior direito).<br><br>
<img width="886" height="471" alt="image" src="https://github.com/user-attachments/assets/cc931f35-23b2-430d-bd75-0fb88248a9b2"/><br><br>

4. Clique em `Create Account`.<br><br>
<img width="886" height="471" alt="image" src="https://github.com/user-attachments/assets/b5848577-68c4-48e6-9597-a6e83d672aaa" /><br><br>

5. Preencha os dados, aceite os termos e registre-se.<br><br>
<img width="886" height="471" alt="image" src="https://github.com/user-attachments/assets/2a9ba434-d467-4346-b9b2-fda0d78a8075" /><br><br>

6. Valide o e-mail e configure a senha.<br><br>

---

## 💻 Instalando o CubeIDE
Vamos fazer o download e a instalação do software STM32CubeIDE. Siga os passos:<br><br>

1. Entre na sua conta ST.<br><br>
<img width="886" height="471" alt="image" src="https://github.com/user-attachments/assets/f7673b66-6111-447e-93d1-ea86277ebdf1" /><br><br>

2. Busque por **CubeIDE**.<br><br>
<img width="886" height="471" alt="image" src="https://github.com/user-attachments/assets/763eb608-4692-4297-96eb-9fe49914101e" /><br><br>

3. Clique em `STM32CubeIDE`.<br><br>
<img width="886" height="471" alt="image" src="https://github.com/user-attachments/assets/e719c3b1-80f7-417f-8bf9-8bf997d22522" /><br><br>

4. Vá até **Get Software**, escolha conforme o seu sistema operacional, clique em `Get latest` para baixar a última versão ou clique em **Select version** para baixar uma versão anterior específica. Aceite os termos para fazer o download.<br><br>
<img width="886" height="471" alt="image" src="https://github.com/user-attachments/assets/351fab50-03b4-459a-bf17-5ed838268821" /><br><br>

5. Extraia os arquivos.<br><br>
<img width="886" height="471" alt="image" src="https://github.com/user-attachments/assets/e0b382bb-f448-42c0-a14d-073d6fecd75f" /><br><br>

6. Rode o instalador.<br><br>
<img width="778" height="606" alt="image" src="https://github.com/user-attachments/assets/161ecc0a-a520-4e05-bca2-e7c4963dfb6b" /><br><br>

7. Finalize a instalação.<br><br>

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
