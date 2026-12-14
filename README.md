# WOSVIP Launcher
**Minecraft Java e Bedrock · Windows e Linux (Wine) · Versão 02.6.6.103**

Launcher independente para gerenciar instalações, escolher carregadores e personalizar seu personagem.

[**Baixar o instalador**](https://github.com/wosvip/wosvip-launcher/releases/latest) · [**Site do projeto**](https://wosvip.github.io/wosvip-launcher/) · [**Releases**](https://github.com/wosvip/wosvip-launcher/releases) · [**Guia do ServidorPlus**](https://wosvip.github.io/wosvip-launcher/guia/)

> **Versão 02.6.6.103:** reconhece se está no Windows ou no Linux (Wine) e se ajusta sozinho; tema Claro, Escuro ou Automático. Testada no Windows 11 (64 bits); suporte ao Linux em testes.

## Conheça o launcher
![Tela inicial do WOSVIP Launcher](assets/inicio.webp)

### Recursos
- Perfis Minecraft Java com **Vanilla, Fabric, Forge e NeoForge**.
- Login Microsoft e restauração de sessão com conta Minecraft Java válida.
- Visualização 3D de skins, capas oficiais e integração com **MinecraftCapes**.
- Gerenciamento de instalações e atalhos para pastas do Minecraft e mods.
- Backup dos mundos em `.zip` e exclusão de instalação com envio para a Lixeira.
- Detecção de Java, ajustes de RAM e resolução e ferramentas de diagnóstico.
- Minimização do launcher ao abrir o jogo e restauração ao encerrar.
- **Atualização automática** pelo GitHub Releases.
- **Quadro de anúncios** na página Início, com imagens e GIFs animados.
- **Tema Claro, Escuro ou Automático** (igual ao Windows), em Configurações → Aparência.
- **Windows ou Linux:** o launcher mostra embaixo do relógio onde está instalado e, no Linux, abre as pastas no gerenciador de arquivos do Linux.
- **Minecraft Bedrock:** aba Bedrock Edition que reconhece o Bedrock oficial (Microsoft Store), abre o jogo com um clique e mostra as notas de versão oficiais. Sem o jogo instalado, leva à página dele na Microsoft Store.

## Como instalar
1. Abra a [última versão em Releases](https://github.com/wosvip/wosvip-launcher/releases/latest) e baixe o arquivo `WOSVIP_Launcher_<versão>_Setup.exe`.
2. Execute o instalador e siga as telas (Avançar → Instalar → Concluir). Não é preciso ser administrador.
3. Se o Windows mostrar "O Windows protegeu o computador", clique em **Mais informações → Executar assim mesmo** (o instalador ainda não tem assinatura digital).

Para atualizar manualmente, basta instalar a versão nova por cima: perfis, mundos, skins e login são preservados.

### No Linux (pelo Wine) — em testes
Funciona em sistemas como AnduinOS, Q4OS/XPQ4 e Ubuntu.
1. Instale o Wine com a parte de 32 bits (o instalador é de 32 bits). Em sistemas baseados em Debian/Ubuntu:
   ```
   sudo dpkg --add-architecture i386
   sudo apt update
   sudo apt install wine wine32:i386
   ```
2. Baixe o instalador em [Releases](https://github.com/wosvip/wosvip-launcher/releases/latest) e rode pelo terminal:
   ```
   cd ~/Downloads
   wine WOSVIP_Launcher_<versão>_Setup.exe
   ```
3. O launcher percebe sozinho que está no Linux: mostra **Instalado no Linux** embaixo do relógio, abre as pastas no gerenciador de arquivos do Linux (dá para copiar e colar mods) e guarda os jogos novos em `~/WOSVIPLauncher/Minecraft`.

O login da conta Microsoft pelo Wine ainda pode precisar de ajustes, e o Minecraft Bedrock não roda no Linux.

## Atualizações automáticas
- Ao abrir, o launcher procura uma versão nova em [Releases](https://github.com/wosvip/wosvip-launcher/releases) no máximo **uma vez por semana**.
- Na página **Início**, o botão **Procurar atualizações** faz a busca na hora.
- Quando há versão nova, o launcher mostra as novidades e **só atualiza se você autorizar**. Ao confirmar, ele baixa o instalador, fecha, instala e abre de novo sozinho.
- Sem internet, nada acontece: a busca é repetida na próxima abertura.

## Telas
| Jogar | Instalações |
|---|---|
| ![Jogar](assets/jogar.webp) | ![Instalações](assets/instalacoes.webp) |

| Personagem, skins e capas | Conta Microsoft |
|---|---|
| ![Skins e capas](assets/skins-capas.webp) | ![Conta Microsoft](assets/conta-microsoft.webp) |

![Configurações](assets/configuracoes.webp)

## Mod ServidorPlus
Mod gratuito da wosvip® para Minecraft Java 26.3 com Fabric (homes, warps, economia, loja, habilidades, VIP, minimapa, macros, morph e durabilidade na tela, com Mod Menu e Sodium embutidos).

[**Abrir o guia**](https://wosvip.github.io/wosvip-launcher/guia/) · [**Baixar o guia em PDF**](https://wosvip.github.io/wosvip-launcher/guia/ServidorPlus-Guia.pdf)

## Para a equipe: publicar versões e anúncios
<details>
<summary>Publicar uma versão nova</summary>

1. Aumente a versão no projeto (`.csproj` e `.iss`) e gere o instalador.
2. Em [Releases](https://github.com/wosvip/wosvip-launcher/releases), crie uma release com a tag da versão (ex.: `v2.6.6.97`) e anexe o `WOSVIP_Launcher_<versão>_Setup.exe`.
3. Deixe marcada como **versão mais recente** (não use pré-lançamento). O texto da release aparece como "Novidades" no launcher.
</details>

<details>
<summary>Trocar o anúncio da página Início</summary>

O launcher lê [`anuncio/anuncio.json`](anuncio/anuncio.json). Editando esse arquivo (e as imagens da pasta `anuncio/`), a mudança aparece na próxima vez que o launcher abrir, sem gerar versão nova.

```json
{
  "trocar_a_cada_segundos": 10,
  "anuncios": [
    {
      "ativo": true,
      "titulo": "Feliz Natal, jogadores!",
      "mensagem": "A equipe WOSVIP deseja boas festas.",
      "imagem": "natal.gif",
      "link": "https://github.com/wosvip/wosvip-launcher",
      "botao": "Saiba mais",
      "cor_fundo": "#16241B",
      "cor_texto": "#FFFFFF",
      "inicio": "2026-12-01",
      "fim": "2026-12-26"
    }
  ]
}
```

- `imagem`: arquivo da pasta `anuncio/` ou link `https://` completo. PNG, JPG ou **GIF animado**.
- `link` e `botao` são opcionais. Só imagem, sem título e sem mensagem, vira um banner clicável.
- `inicio` e `fim` (formato `AAAA-MM-DD`) fazem o anúncio aparecer e sumir sozinho.
- Vários anúncios se revezam a cada `trocar_a_cada_segundos`. Use `"ativo": false` para esconder um anúncio.
</details>

## Aviso
Projeto independente e não oficial, sem vínculo, patrocínio ou endosso da Microsoft, Mojang ou Minecraft. Destinado a usuários com licença válida do Minecraft: Java Edition. Não contorna autenticação nem verificações de propriedade do jogo.
