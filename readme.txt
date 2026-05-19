=========================================================
PROJETO FINAL: MEU PRIMEIRO AMBIENTE VR
=========================================================
Nome: Samuel Azevedo de Farias
Curso: Web 3.0 - Residência em TIC 29
Data: 19 de Maio de 2026

1. DESCRIÇÃO DO PROJETO
Este projeto consiste em uma "Praça de Descanso Virtual", um ambiente simples e imersivo desenvolvido em Realidade Virtual utilizando a Unity e o Meta XR SDK. O objetivo foi criar um espaço relaxante e otimizado (low poly), garantindo boa performance mesmo em hardwares mais limitados (sem GPU dedicada).

2. ELEMENTOS DA CENA
O ambiente foi construído cumprindo todos os requisitos da atividade:
- Terreno: Plano com textura de gramado para livre caminhada.
- Objetos 3D (Mínimo de 5): Foram utilizados modelos otimizados compreendendo: Árvore, Banco de Praça, Arbusto, Pedra e Poste de Luz.
- Skybox: Foi implementado um Skybox customizado (CasualDay4K) para melhorar a imersão e iluminação ambiente.
- Jogador: XR Origin configurado para movimentação e visualização correta da escala.

3. ORGANIZAÇÃO E HIERARQUIA
A hierarquia (Hierarchy) da cena foi devidamente estruturada utilizando objetos vazios (Empty GameObjects) como pastas lógicas para manter o projeto limpo:
- [--- ENVIRONMENT ---]: Contém o chão, iluminação e todos os objetos de cenário.
- [--- PLAYER ---]: Contém o rig do XR Origin.

4. REFLEXÃO DE APRENDIZADO
Durante o desenvolvimento deste projeto, o principal aprendizado foi entender a importância da otimização e organização dentro da Unity. Trabalhar com modelos Low Poly e gerenciar corretamente a hierarquia da cena provou ser essencial para manter o projeto escalável. Além disso, a configuração do Meta XR SDK (XR Plugin Management e XR Origin) demonstrou na prática como a plataforma lida com o rastreamento (tracking) da câmera e a integração do jogador com o mundo virtual.
=========================================================