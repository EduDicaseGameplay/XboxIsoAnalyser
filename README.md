# Xbox 360 ISO Analyzer CLI

Analisador de metadados profissional e de alta precisão para arquivos de imagem de disco (ISO) do Xbox 360 e Xbox Clássico. Esta ferramenta processa a imagem física para extrair de forma automática informações críticas diretamente dos executáveis internos.

## ✨ Recursos Principais

- **Localizador Universal GDFX**: Heurística de varredura ultrarrápida que identifica partições usando setores conhecidos e técnicas de varredura setor a setor.
- **Análise Inteligente de Metadados (`default.xex`)**: Extrai dados integrados como `TitleID`, `MediaID`, número/quantidade de discos, região de compatibilidade e a assinatura do publicador.
- **Suporte a Jogos Clássicos (`default.xbe`)**: Reconhece inteiramente executáveis do Xbox Original, incluindo a descriptografia de certificados de segurança e identificadores legados.
- **Mapeamento de Nomes Integrados**: Carrega um banco de títulos embutido (`titles.json`), além de implementar algoritmos refinados de pontuação para identificar nomes reais de jogos codificados nos cabeçalhos binários.
- **Mecanismo de Salvamento Local**: Organiza cada jogo lido em uma estrutura centralizada salvando os resultados de forma incremental no banco local formatado `BD_Json_Xbox360/games.json`.

---

## 📸 Interface

<p align="center">
  <img src="assets/screenshot1.png" width="800"/>
</p>

<p align="center">
  <img src="assets/screenshot2.png" width="800"/>
</p>

---

# 👨💻 Desenvolvido por

**Eduardo Henrique**
Canal: **Edu Dicas e Gameplay**