<p align="center">
  <img src="res/128x128.png" width="96" alt="Ícone do Nullpoint">
</p>

<h1 align="center">Nullpoint</h1>

<p align="center">
  Um app de acesso remoto personalizado, baseado no <a href="https://github.com/rustdesk/rustdesk">RustDesk</a>.<br>
  <a href="README.md">English</a> · <b>Português</b> · <a href="README.es.md">Español</a>
</p>

---

## Sobre

O Nullpoint é um fork do RustDesk 1.5.0 com visual próprio e um build voltado para o acesso não assistido no Linux com Wayland. Ele mantém o protocolo do RustDesk, então se conecta com clientes RustDesk comuns, nos dois sentidos.

> O Nullpoint é um projeto independente, sem ligação oficial com o RustDesk ou com a Purslane Tech Pte. Ltd.

## O que muda em relação ao RustDesk

- **Identidade visual:** ícone e logo novos, paleta roxa no tema escuro e um tema claro em lilás suave.
- **Nome Nullpoint em toda a interface:** título da janela, bandeja, página Sobre e todas as traduções. Os textos que falam do RustDesk de verdade (a rede pública, o RustDesk Server Pro, os créditos) continuam com o nome original.
- **Acesso não assistido no Wayland:** o build usa captura de tela DRM/KMS (libdrmtap), então dá para acessar o computador sem ninguém na frente: com a sessão aberta, com a tela bloqueada e na tela de login depois de reiniciar.
- **Sem avisos de atualização do RustDesk:** o Nullpoint ainda não tem um canal de atualização próprio, então os avisos de novas versões do RustDesk ficam desligados.
- **Créditos na página Sobre:** "Baseado no RustDesk", a licença e um link para este código-fonte.

Os identificadores técnicos (nome do pacote, executável, pasta de configuração, serviço do sistema) continuam como `rustdesk` de propósito. Trocar esses nomes quebraria a compatibilidade e dificultaria acompanhar as atualizações do RustDesk.

## Testado em

- Ubuntu 26.04 LTS (GNOME, sessão Wayland)
- AMD Radeon 610M com Mesa 26.2
- Conexões a partir do RustDesk 1.4.9 no Android

## Como compilar

O Nullpoint compila do mesmo jeito que o RustDesk. Primeiro instale as dependências do [guia de build do RustDesk](https://rustdesk.com/docs/en/dev/build/), mais o `meson` e o `ninja` para a libdrmtap. Depois:

```bash
git clone --recurse-submodules https://github.com/KawaDavid/nullpoint.git
cd nullpoint

# O projeto usa o Flutter 3.24.5
export PATH="/caminho/para/flutter-3.24.5/bin:$PATH"
# Necessário com o GCC 15
export CXXFLAGS="-include cstdint"

python3 build.py --flutter --drm
```

Isso gera o `rustdesk-unattended-wayland-1.5.0.deb`. Sem o `--drm`, sai o `rustdesk-1.5.0.deb`, um build comum, sem acesso não assistido no Wayland.

## Como instalar

```bash
sudo apt install ./rustdesk-unattended-wayland-1.5.0.deb
```

O pacote substitui uma instalação comum do `rustdesk`. O app aparece como Nullpoint no menu de aplicativos.

## Como configurar o acesso não assistido

1. Instale o pacote com DRM acima. O serviço do sistema inicia sozinho.
2. Abra o Nullpoint, vá em **Configurações → Segurança** e desbloqueie as configurações de segurança.
3. Defina uma senha permanente forte (12 caracteres ou mais) e escolha aceitar sessões por senha.
4. Ative a autenticação de dois fatores.
5. Confira se o serviço está rodando:

   ```bash
   systemctl is-active rustdesk   # deve mostrar "active"
   ```

## Comportamentos conhecidos

- **Tela de login:** ao conectar na tela de login depois de reiniciar, a conexão cai quando o usuário entra na conta ("Connection reset by peer"). É só reconectar que funciona normalmente.
- **Aviso sobre o Wayland:** a tela inicial ainda mostra o aviso do RustDesk dizendo que o suporte ao Wayland é experimental. Com o build com DRM, o acesso não assistido funciona no Wayland mesmo assim.

## Segurança

Quem tiver o seu ID e a sua senha consegue controlar o seu computador. Use uma senha forte e a autenticação de dois fatores, e nunca compartilhe prints que mostrem os dois.

O Nullpoint é baseado no RustDesk 1.5.0 e não recebe as correções de segurança do RustDesk automaticamente. Elas entram quando este fork é sincronizado com o projeto original.

## Licença e créditos

O Nullpoint usa a licença [GNU AGPL-3.0](LICENCE), a mesma do RustDesk. O código original é copyright da Purslane Tech Pte. Ltd. e dos colaboradores do RustDesk. O nome RustDesk pertence aos seus donos e aparece aqui só para dar o crédito ao projeto original.
