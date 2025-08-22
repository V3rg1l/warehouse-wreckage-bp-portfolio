# Warehouse Wreckage (Study) — UE5 Blueprints (no assets)

**Resumo:** protótipo em primeira pessoa: lançar “cannonballs” e derrubar objetos num armazém (Warehouse).  
Primeira parte do curso: prática de **Blueprints**, **física por massa**, **materiais** e **iluminação**.

## O que foi implementado
- **Blueprints-only** (sem C++ nesta fase).
- Conceitos: Branch/Comparisons, variáveis, funções/eventos, organização no **Level Blueprint**.
- **Física**: Simulate Physics + Mass (interação com projéteis).
- **Materiais/Iluminação**: ajustes básicos para feedback.
- Input em primeira pessoa (mover/olhar/disparar projétil).

## Blueprints/itens do estudo (referência textual)
- `BP_Projectile` — projétil (“cannonball”) para empurrar/derrubar.
- `BP_BarrelOrange` — barril com física (Simulate Physics + Mass).
- `Main.umap` — mapa de teste/organização do cenário.

## Dependência de conteúdo (Fab / Marketplace)
Este repositório **não inclui assets** (licença).  
Para rodar localmente, **adicione ao seu projeto** o pacote **gratuito** abaixo no **Fab**:

- **Industry Props Pack 6** — autor *SilverTM* (Fab):  
  https://www.fab.com/listings/b5603e44-e1b0-4346-9c3d-04887aa9f87d

> Baixe via **Epic Games Launcher (Vault)** ou **Window → Fab** dentro do UE5.

## Como reproduzir (UE 5.6)
1. Instale **Unreal Engine 5.6**.
2. Crie um projeto “First Person (Blueprint)” ou abra o seu projeto de estudos.
3. **Adicione** o *Industry Props Pack 6* (Launcher → Vault → Add to Project **ou** Window → Fab → My Items → Add).
4. Monte o cenário com os props (barris/caixas), ative **Simulate Physics** nos desejados e teste o `BP_Projectile`.

## Roadmap
- HUD (munição/score) via UMG.
- Reset/Restart do level (tecla/botão).
- Versão **C++** do lançador (projeto paralelo).

## Observações de licença
- Sem `.uasset/.umap` de Fab/Marketplace neste repo.
- Repositório público de **portfólio/estudo** (texto-only).

## Meta
- Unreal Engine: **5.6**
- Plataforma: Windows
