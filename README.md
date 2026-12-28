# Sick Azul Reload

Tema inspirado em Persona 3 Reload para o Spicetify no Android. A imagem de fundo é fixa e acompanha o tema. A paleta combina azul-marinho, branco e ciano, com mais contraste nos controles e cartões translúcidos.

## Aplicar o tema

Em **Spotify → Configurações e privacidade → Spicetify → Aparência → Marketplace**, procure **Sick Azul Reload**. Se já estiver usando o tema, selecione outro tema e aplique este de novo quando o catálogo atualizar. Deixe o desfoque desligado e reinicie o Spotify. Requer o patch **Theme colors** e Android 11 ou superior.

## Personalizar o início no Android

A instalação pelo Marketplace aplica o fundo e as cores. Para escolher seções e abas, use a [extensão opcional para Morphe](Sick-Azul-Reload-Home.mpp). Essa edição é experimental e foi preparada para **Spotify 9.2.4.2644**, build **148916300**.

1. Abra o pacote MPP como fonte local no [Morphe](https://morphe.software/), em vez de carregar a mesma fonte duas vezes. Use sua própria cópia original do Spotify compatível. Selecione somente **Theme colors**, **Pin shortcuts on Home** e **Spicetify extensions**. Para atualizar uma instalação existente, mantenha a mesma chave de assinatura. Desinstalar o app apaga dados locais e downloads.
2. Abra o início uma vez. Depois acesse **Configurações e privacidade → Spicetify → Início e navegação → Personalizar início**. O mod lista as seções recebidas nesse aparelho.
3. **Início limpo** exibe apenas as seções que você ativar. Você pode ocultar Recentes, Principais escolhas, Músicas novas e Parecido com. Em **Fixar atalhos**, escolha as playlists e os álbuns que quer manter.
4. Em **Artistas e músicas**, adicione um nome por linha. O filtro oculta a seção inteira se reconhecer o nome no título ou nos dados disponíveis. Quando o Spotify envia apenas identificadores, prefira desligar a seção. **Mostrar tudo** restaura a visibilidade e limpa os filtros. Reinicie o Spotify para aplicar.

Os filtros atuam na tela inicial deste aparelho. O histórico e o perfil musical da conta permanecem intactos. A extensão também ajusta o contraste dos selos de conteúdo explícito que consegue identificar. O resultado pode variar conforme o componente usado pelo Spotify.

## Código e testes

[Fontes da edição Android e instruções de compilação](Sick-Azul-Reload-Fontes.zip). Baseada no [Spicetify Android 1.4.0](https://github.com/spicetify/morphe-patches/releases/tag/v1.4.0), sob GPL-3.0, com licença e avisos no arquivo de fontes. A instalação foi testada até a tela de login. O painel e os filtros foram testados em emulador com seções de exemplo. A reprodução e o conteúdo de uma conta real ainda precisam de validação.