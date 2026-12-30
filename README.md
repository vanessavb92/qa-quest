<div align="center">

# 🕵️ QA Quest: Um Dia na Squad

**Simulador interativo no navegador para QAs iniciantes praticarem a rotina real de uma squad de tecnologia.**

[![Jogar Agora](https://img.shields.io/badge/▶_Jogar_Agora-GitHub_Pages-2ea44f?style=for-the-badge)](https://vanessavb92.github.io/qa-quest/)
[![HTML5](https://img.shields.io/badge/HTML5_Canvas-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/API/Canvas_API)
[![JavaScript](https://img.shields.io/badge/JavaScript_ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Open Source](https://img.shields.io/badge/Open_Source-Contribua-6e40c9?style=for-the-badge&logo=github)](https://github.com/vanessavb92/qa-quest/issues)

[Jogar Online](https://vanessavb92.github.io/qa-quest/) • [Preview](#-preview) • [Fases](#-fases-do-expediente) • [Arquitetura](#-stack-e-arquitetura) • [Como Rodar](#-como-executar-localmente) • [Contribuir](#-como-contribuir)

</div>

---

## 📸 Preview

<div align="center">
  <img src="assets/tela-inicial.png" alt="Tela inicial do QA Quest: Um Dia na Squad" width="100%" />
  <br />
  <sub><b>Tela inicial</b> — Apresentação da squad na PixelPay Tech e início do expediente às 09:00</sub>
</div>

<br />

| Escritório & Fase 1 (Refinamento Shift-Left) | Quadro de Medalhas (7 Conquistas) |
| :---: | :---: |
| <img src="assets/fase1-refinamento.png" alt="Gameplay da Fase 1 no escritório da squad" width="100%" /> | <img src="assets/medalhas.png" alt="Quadro com as 7 medalhas colecionáveis" width="100%" /> |

---

## 🎯 Sobre o Projeto

Quem está começando em **Quality Assurance (QA)** costuma estudar muita teoria, mas sente falta de viver as decisões práticas de uma squad antes da primeira oportunidade.

O **QA Quest** simula um expediente completo (das 09:00 às 18:00) na empresa fictícia **PixelPay Tech**. Durante o dia, você toma decisões técnicas, foge de pegadinhas clássicas de projeto, caça bugs reais em um mini-app com DevTools simulado e coleciona medalhas enquanto desbloqueia conceitos no **Caderno do QA**.

---

## 👥 A Squad (PixelPay Tech)

| Personagem | Papel | Perfil no Jogo |
| :--- | :--- | :--- |
| 🕵️ **Você** | Analista de QA | Evolui de Estagiário QA até QA Sênior conforme acerta as decisões. |
| 💻 **Leo** | Desenvolvedor | Autor do clássico *"Na minha máquina funciona!"*. |
| 📋 **Carla** | Product Owner (PO) | Foco em prazo, regras de negócio e entregas rápidas. |
| ☕ **Rafa** | Tech Lead (TL) | Cuida da arquitetura, estabilidade do servidor e deploy seguro. |
| ✨ **Bia** | Mentora QA | Explica a teoria por trás de cada desafio e dá dicas práticas. |

---

## 🗺️ Fases do Expediente

| Horário | Fase | O que você pratica |
| :--- | :--- | :--- |
| **09:00** | Refinamento (*Shift-Left*) | Levantar lacunas e critérios de aceite de uma User Story antes do código existir. |
| **11:00** | Análise de Valor Limite (BVA) | Selecionar a massa de testes mínima e eficiente para regra de parcelamento. |
| **14:00** | Teste Exploratório em HML | Caçar 3 bugs reais em um mini-app de Checkout usando Console e Network (DevTools). |
| **16:00** | Bug Report & Severidade vs. Prioridade | Estruturar reportes claros e diferenciar impacto técnico de urgência de negócio. |
| **17:30** | Deploy de Sexta & Boss Final | Definir estratégia de Reteste, Regressão e Smoke Test + 3 pegadinhas finais. |

---

## 🏆 Gamificação

- **Sistema de Patentes:** `Estagiário QA` → `QA Júnior` → `QA Pleno` → `QA Sênior`.
- **Saúde do Produto:** decisões erradas reduzem a qualidade e podem derrubar o servidor da squad.
- **7 Medalhas Colecionáveis:** Olho de Águia, Mestre das Bordas, Caçador de Bugs, Escriba de Evidências, Guardião da Produção, Imune a Pegadinhas e Selo QA PixelPay.
- **Caderno do QA:** glossário interativo desbloqueado conforme você conclui cada fase.

---

## 🛠️ Stack e Arquitetura

O projeto foi desenhado em **arquivo único (`index.html`)**, sem build step ou dependências de instalação, para facilitar o estudo e a contribuição de iniciantes:

- **HTML5 & Canvas 2D:** escritório animado e personagens interativos.
- **JavaScript Vanilla (ES6+):** engine de fases, estado do jogo e simulador de Checkout/DevTools.
- **Tailwind CSS (CDN):** estilização responsiva.
- **Web Audio API:** efeitos sonoros sintetizados no navegador (sem arquivos `.mp3`/`.wav`).

---

## 🚀 Como Executar Localmente

Nenhuma instalação de runtime ou pacote é necessária:

```bash
# 1. Clone o repositório
git clone [https://github.com/vanessavb92/qa-quest.git](https://github.com/vanessavb92/qa-quest.git)

# 2. Acesse a pasta do projeto
cd qa-quest

# 3. Abra o arquivo index.html diretamente no navegador
```

---

## 🤝 Como Contribuir

Este projeto é **código aberto** para evoluir com a comunidade de QA e Dev.

1. Faça um **Fork** do repositório.
2. Crie uma branch para sua melhoria:
   ```bash
   git checkout -b feat/nova-fase-api
   ```
3. Faça o commit das alterações:
   ```bash
   git commit -m "feat: adiciona fase de testes de API REST"
   ```
4. Envie para o seu fork (`git push origin feat/nova-fase-api`) e abra um **Pull Request**.

### 💡 Ideias de Evolução (Roadmap)
- [ ] Fase 6: Testes de API REST (status HTTP, contratos JSON e autenticação).
- [ ] Fase 7: Introdução a Automação E2E (seletores resilientes e flakiness).
- [ ] Modo Desafio contra o relógio e placar salvo no `localStorage`.
- [ ] Novos cenários reais sugeridos pela comunidade.

---

<div align="center">
  Feito como projeto open source para a comunidade de QA. Se o projeto te ajudou, deixe uma ⭐ no repositório!
</div>
