# Pads Contínuos

App de pads contínuos para louvor e música ambiente.

- **12 tons** com fade in e fade out, acordes (5ª, Maior, Menor, Sus2, Sus4) e oitava
- **6 timbres gravados** (Warm, Strings, Coral, Órgão, Shimmer, Cristal) + Sub e Ar sintetizados
- **Faders por timbre**, Brilho, Movimento, Volume e **equalizador** (grave, médio, agudo)
- **Carregar seu próprio pad** (arquivo em Dó): vira loop e é transposto para os 12 tons
- **Presets** com nome
- **Metrônomo** com BPM, tap tempo, compasso, subdivisão e sons personalizáveis
- **Tema claro e escuro**, 10 paletas de duas cores em cada

## Estrutura

| Pasta | O que é |
|---|---|
| `app/` | App Android. O áudio roda nativo (`PadEngine.java`) e a tela é HTML (`app/src/main/assets/index.html`) |
| `app/src/main/assets/pads/` | Os 6 loops de pad (WAV, 32 kHz) |
| `web/index.html` | Versão para navegador (áudio pela Web Audio, tudo em um arquivo) |
| `.github/workflows/build.yml` | Gera o APK automaticamente |

## Gerar o APK

1. Envie tudo para um repositório no GitHub (branch `main`).
2. Abra a aba **Actions**: o build "Build APK Pads Contínuos" começa sozinho (uns 5 a 8 minutos).
3. Baixe o `PadsContinuos-nativo-N.apk` em **Releases**.
4. No celular, autorize "instalar apps de fontes desconhecidas" e instale.

Se o build falhar, abra o passo **Compilar APK** e copie as linhas a partir de `error:` ou `What went wrong`.
Também dá para gerar pelo Android Studio: abra a pasta e use **Build → Build APK(s)**.

## Versão web

Abra `web/index.html` no navegador. Para publicar de graça, ative o **GitHub Pages** (Settings → Pages) apontando para a pasta `web`.
