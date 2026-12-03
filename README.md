- **Nome do time:** Banco de bancos
- **Tema do trabalho:** GTA 6 (formulário web com HTML, CSS, Python/Flask e MySQL)
- **Nome da equipe:** Arthur Henrique
- **Vídeo de apresentação:** [Assistir no YouTube](https://www.youtube.com/watch?v=cL06XPcMFeA)

---

## Objetivo e Funcionamento

O sistema permite que usuários naveguem por uma aplicação temática de GTA 6, preencham um formulário de interesse e visualizem em tempo real todos os registros armazenados no banco de dados.

O fluxo funciona em três etapas:
1. O usuário acessa a página inicial e navega até o formulário de cadastro.
2. Ao enviar o formulário (`POST`), o back-end em Flask captura os dados digitados e executa um comando `INSERT` no MySQL.
3. Após gravar os dados, o usuário é redirecionado automaticamente para a página de listagem, onde o sistema executa um `SELECT` no banco e exibe todos os jogadores cadastrados em uma tabela.

---

### Como rodar
- **Tecnologias:** HTML, CSS, Python (Flask) e MySQL.
- **Passo a passo:** Rode o script SQL abaixo no MySQL, instale as dependências com `pip install flask mysql-connector-python` e execute `python app.py` dentro da pasta `gta6`.

### Estrutura de pastas
```text
gta6/
├── app.py
├── templates/
│   ├── index.html
│   ├── formulario.html
│   └── dados.html
└── static/
    └── estilo.css
```

### Banco de dados

```sql
CREATE DATABASE IF NOT EXISTS gta6_db;
USE gta6_db;

CREATE TABLE IF NOT EXISTS jogadores (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    nick_jogo VARCHAR(100) NOT NULL,
    vai_jogar VARCHAR(20) NOT NULL
);
```
