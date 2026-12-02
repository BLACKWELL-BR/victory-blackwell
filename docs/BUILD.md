# Compilação e testes

Use uma toolchain Rust estável com Cargo. Na raiz deste pacote, execute:

    cargo build --release --locked
    cargo test --locked
    cargo run --release --locked

O laboratório usa apenas a biblioteca padrão do Rust. O programa gera o input e imprime uma tabela CSV. Cada braço executa 400 transformações com um destino pré-alocado. O braço de reuso aquece seu buffer antes da medição.
