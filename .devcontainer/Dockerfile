FROM rust:1.101.0-trixie

ARG DEV_USERNAME=dev
ARG DEV_GROUPNAME=dev
ARG DEV_UID=1000
ARG DEV_GID=1000

#　パッケージのインストール
RUN apt update && apt install -y \
    fonts-noto-cjk \
    mingw-w64 \
&& apt clean \
&& rm -rf /var/lib/apt/lists/*

# ターゲットの追加
RUN rustup target add x86_64-pc-windows-gnu

# ユーザーとグループ作成
RUN groupadd -g ${DEV_GID} ${DEV_GROUPNAME}
RUN useradd -m -s /bin/bash -u ${DEV_UID} -g ${DEV_GID} ${DEV_USERNAME}

# エイリアス設定を反映
COPY --chown=${DEV_UID}:${DEV_GID} ./.devcontainer/.aliases /home/${DEV_USERNAME}/.bash_aliases
