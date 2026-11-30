# Estilo — App Style Fitness (demo K8)

- **Personalidade:** academia de bairro com atitude ("No pain, no gain"). Suave, com encanto só em momentos raros (abertura, fim de treino, medalha).
- **Paleta:** fundo #0A0A0B / #070708 · cartão #151518 · linha #26262C · texto #F6F6F7 · apoio #A1A1AA · laranja da marca #EB8734 (texto escuro #160A02) · verde de presença #6EE7A0.
- **Fontes:** Oswald nos números e títulos de destaque, Inter no resto.
- **Movimento:** tokens --ease-out cubic-bezier(0.23,1,0.32,1), --db 200ms, --ds 300ms. Cartões com 3D inclinam no toque (máx. 10°). Ken Burns e brilho só na abertura, uma vez. Respeitar prefers-reduced-motion.
- **Fotos:** usar fotos reais da academia (salão, catraca, armários). Nunca mostrar rosto de aluno sem autorização: recortar ou desfocar.
- **Proibido:** gradiente roxo genérico, emoji em título, foto de banco apresentada como da academia, números inventados sem a nota "de exemplo".

## Regras aprendidas
- Ao terminar uma ação (treino, exercício, post), levar o usuário para a próxima tela.
- Logo grande na abertura empurrou os botões para fora da tela: no máximo 56vw; abaixo de 700 px de altura, esconder os chips.
- `.hero:active` sobrescrevia a inclinação 3D: a regra do tilt precisa de especificidade maior.
- Medalhas e desafio contam só os dias em que a academia abre (sem domingos e feriados).
