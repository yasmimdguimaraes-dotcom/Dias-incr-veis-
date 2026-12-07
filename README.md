# DIAS ESPECIAIS

Jogo 2D indie *cozy* de floricultura, criatividade, gerenciamento e narrativa em pixel art.

## Como Jogar

- **Diretamente no navegador:** abra o arquivo `index.html`.
- **Ou via servidor local Node.js:**
  ```bash
  node server.js
  ```
  Em seguida acesse `http://localhost:3456`.

## Controles

- **WASD / Setas direcionais:** Movimentação da protagonista
- **E:** Interagir com áreas da loja, canteiros, clientes, portas e moradores
- **Espaço:** Confirmar diálogos / avançar falas
- **1 / 2:** Selecionar opções durante diálogos com escolhas
- **C:** Abrir o Almanaque das Flores da Vó
- **M:** Abrir o Mapa da Vila das Acácias e Relacionamentos
- **ESC:** Menu de pausa, salvamento e configurações

## Testes Automatizados

```bash
node --test tests/game.test.js
```
