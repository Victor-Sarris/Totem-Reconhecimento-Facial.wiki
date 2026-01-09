# Bem-vindo à Wiki do Projeto Totem-Reconhecimento-Facial

## 🎯 Sobre o Projeto
O **Totem-Reconhecimento-Facial** é um sistema de controle de acesso inteligente desenvolvido para modernizar e agilizar a entrada de pessoas no **Instituto Afeto**. O projeto utiliza técnicas avançadas de Visão Computacional e Inteligência Artificial para realizar a verificação de identidade de forma rápida e segura.

O núcleo do sistema baseia-se na extração de características faciais (embeddings) utilizando **Redes Neurais Convolucionais (CNNs)**. O sistema converte a imagem do rosto em uma assinatura vetorial única, permitindo a comparação precisa entre o rosto capturado e o banco de dados de usuários cadastrados.

## 🛠️ Arquitetura e Hardware
A arquitetura do projeto é híbrida, combinando o poder de processamento de um computador de placa única (SBC) com a versatilidade de microcontroladores para captura de imagem.

### Principais Componentes:

#### 1. Labrador 32-Bits (Core de Processamento)
Responsável por rodar os algoritmos de reconhecimento facial, gerenciar o banco de dados e controlar a lógica de acesso.
![Labrador 32 Bits](https://cdn.oceanserver.com.br/lojas/caninosloucos/uploads_produto/produto-634dbf5e12614.jpg)

#### 2. ESP32-CAM (Captura de Imagem)
Módulo compacto utilizado para capturar as imagens dos usuários e transmiti-las para o processamento central.
![ESP32-CAM](https://imgs.search.brave.com/8PEYC7iWb5kUWnyLFmmanPbLzRSrFiwVr0HKx2WfpuA/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly9jZG4u/YXdzbGkuY29tLmJy/LzYwMHgxMDAwLzc4/Lzc4MTUwL3Byb2R1/dG8vNDgyNTA2OTMv/YTE5NTI5NzI4Ny5q/cGc)

#### 3. Interface Visual
Utilização de um display (ex: LCD 7" IPS) para feedback visual ao usuário (instruções de posicionamento, confirmação de acesso, etc.).

## 🚀 Tecnologias Envolvidas
* **Linguagem:** Python / C++ (para o ESP32)
* **IA & Visão Computacional:** Redes Neurais Convolucionais (CNN) para geração de *face embeddings*.
* **Bibliotecas:** (Sugestão: dlib, face_recognition, OpenCV, TensorFlow - *ajuste conforme o que você usou de fato*).

## 📋 Funcionalidades
* Cadastro e gerenciamento de usuários.
* Detecção facial em tempo real.
* Comparação vetorial para validação de identidade.
* Acionamento de periféricos (catracas, fechaduras ou LEDs) após validação positiva.