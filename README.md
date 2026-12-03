<div align="center">

<img src="docs/assets/home-personalizado.png" width="960" alt="Tela inicial personalizada do Free My TV em uma Android TV">

# Free My TV — Personalização Lockva

**Uma tela inicial personalizada para Android TV e Google TV.**

[Baixar APK](https://github.com/lockva/free-my-tv/releases/latest) · [Instalação](#instalação) · [Reverter para o launcher original](#como-voltar-ao-launcher-original) · [Projeto original](https://github.com/simbasjungles/free-my-tv)

</div>

Este repositório é um fork pessoal do [Free My TV](https://github.com/simbasjungles/free-my-tv), adaptado para uso em Android TVs, incluindo Xiaomi Mi TV Stick 4K e projetores Android TV.

## O que foi personalizado

- Widget de desempenho na tela inicial com FPS, resolução, frequência máxima informada pela tela, nome do dispositivo e uso de CPU, RAM e armazenamento.
- Indicadores de Wi-Fi e Bluetooth com cor adaptável ao tema e estado atualizado pelo Android.
- Seta abaixo da bandeja de apps para indicar que há mais opções ao abrir o painel inferior.
- Botão para fechar apps em segundo plano e atalho para remover o app selecionado da bandeja durante a reorganização.
- Protetor de tela com fundo preto e layout simplificado de data e horário.
- Identidade visual e ajustes de desempenho feitos para o uso em dispositivos Android TV com recursos limitados.

O Free My TV não precisa de root. O modo de launcher pode ser revertido pelo próprio app; os aplicativos de sistema selecionados pelo modo Free My TV são desativados, não desinstalados.

## Baixar e instalar

Baixe `FreeMyTV.apk` na [release mais recente](https://github.com/lockva/free-my-tv/releases/latest). A versão personalizada atual é **1.1.5**.

1. Na TV, habilite as Opções do desenvolvedor e a **Depuração USB**. Anote o IP da TV em Configurações → Rede.
2. No computador, instale o Android Platform Tools (`adb`) e conecte à TV na mesma rede:

   ```bash
   adb connect 192.168.1.50:5555
   adb install -r FreeMyTV.apk
   ```

   Troque `192.168.1.50` pelo IP da sua TV. Se o Android pedir confirmação de instalação, aceite na tela.

3. Pressione **Home** na TV e selecione Free My TV como tela inicial.
4. Abra Free My TV → **Início** → **Free My TV**. Quando aparecer a solicitação de depuração USB do próprio app, marque **Sempre permitir** e aceite.

### Atenção à assinatura

Este APK é assinado pela chave privada desta personalização. O APK oficial do projeto original usa outra assinatura; o Android não permite instalar um por cima do outro. Para substituir o oficial, primeiro volte ao launcher original e desinstale o Free My TV oficial. Isso apaga as configurações locais desse app. As atualizações deste fork podem ser instaladas por cima de uma versão anterior assinada pela mesma chave.

## Como voltar ao launcher original

No app, abra Free My TV → **Início** → **Original**. Isso devolve o launcher padrão e restaura os apps que o modo Free My TV desativou. Não é necessário resetar a TV.

Se precisar remover o fork, volte primeiro para **Original** e então desinstale Free My TV nas configurações de aplicativos da TV.

## Compilar a partir do código

O app Android é escrito em Java e usa `build.sh` (sem Gradle). É necessário JDK 17, Android SDK Build Tools 34 e plataforma Android 34. No Windows, use Git Bash ou WSL.

```bash
./build.sh --generic
```

O modo `--generic` não inclui chaves pessoais nem dados de localização de `config.properties`; a cidade e o fuso horário vêm da TV. Para instalar a build, use os passos acima.

A chave de assinatura não é armazenada no GitHub. Guarde uma cópia segura da chave usada para assinar releases: futuras atualizações precisam da mesma chave para instalar sem desinstalar o app.

## Versões para outras plataformas

As alterações visuais e os indicadores de desempenho deste fork são específicos do app Android. Os pacotes webOS e Tizen que existem no código-base não recebem automaticamente esses ajustes.

## Créditos e licença

O projeto deriva do [Free My TV de simbasjungles](https://github.com/simbasjungles/free-my-tv). Consulte [LICENSE](LICENSE) para os termos do código original e deste fork.
