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

O Nullpoint é um fork do RustDesk 1.5.5 com visual próprio, configurado e testado para o acesso não assistido no Linux com Wayland. Ele mantém o protocolo do RustDesk, então se conecta com clientes RustDesk comuns, nos dois sentidos.

> O Nullpoint é um projeto independente, sem ligação oficial com o RustDesk ou com a Purslane Tech Pte. Ltd.

## O que muda em relação ao RustDesk

- **Identidade visual:** ícone e logo novos, paleta roxa no tema escuro, um tema claro em lilás suave e quadros de aviso roxos.
- **Nome Nullpoint em toda a interface:** título da janela, bandeja, página Sobre e todas as traduções. Os textos que falam do RustDesk de verdade (a rede pública, o RustDesk Server Pro, os créditos) continuam com o nome original.
- **Acesso não assistido no Wayland:** usa a captura de tela DRM/KMS do RustDesk (libdrmtap), então dá para acessar o computador sem ninguém na frente: com a sessão aberta, com a tela bloqueada e na tela de login depois de reiniciar.
- **Sem avisos de atualização do RustDesk:** o Nullpoint ainda não tem um canal de atualização próprio, então a verificação de atualizações do RustDesk fica desligada.
- **Créditos na página Sobre:** "Baseado no RustDesk", a licença e um link para este código-fonte.

Os identificadores técnicos (nome do pacote, executável, pasta de configuração, serviço do sistema) continuam como `rustdesk` de propósito. Trocar esses nomes quebraria a compatibilidade e dificultaria acompanhar as atualizações do RustDesk.

## Testado em

- Ubuntu 26.04 LTS (GNOME, sessão Wayland)
- AMD Radeon 610M com Mesa 26.2, libdrmtap 0.6.1
- Conexões a partir do RustDesk 1.4.9 no Android

## Como compilar

O Nullpoint compila do mesmo jeito que o RustDesk. Primeiro instale as dependências do [guia de build do RustDesk](https://rustdesk.com/docs/en/dev/build/), mais o `meson` e o `ninja` para a libdrmtap, e o `flutter_rust_bridge_codegen` 1.80.1 com o `cargo-expand` (as versões exatas estão em `.github/workflows/bridge.yml`). Depois:

```bash
git clone --recurse-submodules https://github.com/KawaDavid/nullpoint.git
cd nullpoint

# O projeto usa o Flutter 3.24.5
export PATH="/caminho/para/flutter-3.24.5/bin:$PATH"
# Necessário com o GCC 15
export CXXFLAGS="-include cstdint"

# Gera a ponte entre Rust e Flutter (necessário também depois de cada sincronização com o RustDesk)
(cd flutter && flutter pub get)
flutter_rust_bridge_codegen --rust-input ./src/flutter_ffi.rs \
  --dart-output ./flutter/lib/generated_bridge.dart \
  --c-output ./flutter/macos/Runner/bridge_generated.h

python3 build.py --flutter
```

Isso gera o `rustdesk-1.5.5.deb`. A captura DRM já vem incluída; com `--no-drm`, o build sai sem ela.

## Como instalar

```bash
sudo apt install ./rustdesk-1.5.5.deb
```

O pacote substitui uma instalação comum do `rustdesk` e também o pacote antigo `rustdesk-unattended-wayland`. O app aparece como Nullpoint no menu de aplicativos. Se a barra lateral mostrar um ícone genérico logo depois de instalar, saia da sessão e entre de novo.

## Como configurar o acesso não assistido

1. Instale o pacote acima. O serviço do sistema inicia sozinho.
2. Na tela inicial, clique em **Habilitar** no aviso sobre o Wayland para ligar a captura de tela DRM. O aviso some quando ela fica ligada.
3. Vá em **Configurações → Segurança**, desbloqueie as configurações de segurança, defina uma senha permanente forte (12 caracteres ou mais) e escolha aceitar sessões por senha.
4. Ative a autenticação de dois fatores.
5. Confira se o serviço está rodando:

   ```bash
   systemctl is-active rustdesk    # deve mostrar "active"
   systemctl is-enabled rustdesk   # deve mostrar "enabled"
   ```

## Comportamentos conhecidos

- **Tela de login:** ao conectar na tela de login depois de reiniciar, a conexão cai quando o usuário entra na conta ("Connection reset by peer"). É só reconectar que funciona normalmente.
- **Parar o serviço:** o botão Parar nas Configurações e a opção de parar na bandeja desligam e desativam o serviço, e o acesso não assistido deixa de funcionar. O app guarda essa escolha na configuração como `stop-service = 'Y'`, e o serviço continua se desligando sozinho enquanto ela estiver lá, mesmo depois de reinstalar o pacote. Para ligar de novo, vá em **Configurações → Geral → Serviço**. Se o serviço continuar desativado, feche o app e corrija a opção manualmente:

   ```bash
   pkill -u "$USER" -x rustdesk
   sudo sed -i "s/^stop-service = 'Y'/stop-service = 'N'/" /root/.config/rustdesk/RustDesk2.toml ~/.config/rustdesk/RustDesk2.toml
   sudo systemctl enable --now rustdesk
   ```

## Segurança

Quem tiver o seu ID e a sua senha consegue controlar o seu computador. Use uma senha forte e a autenticação de dois fatores, e nunca compartilhe prints que mostrem os dois.

O Nullpoint é baseado no RustDesk 1.5.5 e não recebe as correções de segurança do RustDesk automaticamente. Elas entram quando este fork é sincronizado com o projeto original.

## Licença e créditos

O Nullpoint usa a licença [GNU AGPL-3.0](LICENCE), a mesma do RustDesk. O código original é copyright da Purslane Tech Pte. Ltd. e dos colaboradores do RustDesk. O nome RustDesk pertence aos seus donos e aparece aqui só para dar o crédito ao projeto original.
