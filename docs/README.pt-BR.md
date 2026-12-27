# <img src="images/brain.svg" width="34" height="34" alt=""> 20xinaudio

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · **Português (Brasil)** · [Italiano](README.it.md) · [Русский](README.ru.md)

**Upsampling HIFI, suavização 4× e 28 modelos de amplificadores valvulados clássicos. Alterne entre A e B durante a reprodução.**

Windows 10 / 11 x64 · [Instalador](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_setup_Windows_1.2.3.exe) · [ZIP portátil](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_1.2.3_Windows_x64.zip) · [Versões](https://github.com/20xin/20xin/releases/latest) · [Site oficial](https://www.20xin.com/pt-br/)

[Intel macOS 13.4+ · Teste para Mac sem notarização da Apple](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_1.2.3_macOS_x86_64.zip) · [HIFI](https://www.20xin.com/pt-br/#hifi) · [SHA-256](https://github.com/20xin/20xin/releases/download/v1.2.3/SHA256SUMS.txt)

O app usa assinatura ad hoc e não foi notarizado pela Apple. O macOS pode bloquear a primeira abertura. Confira o SHA-256 no site. Se houver bloqueio, guarde o aviso e pare. Mantenha as proteções do sistema ativadas.

## 1.2.3 · Um trecho conhecido, duas formas de ouvir

### Upsampling HIFI · SoXR

Selecione HIFI no roteamento e toque uma faixa local em 1,0×. Comece sem filtros, harmônicos e compensação de ganho. Compare no mesmo volume. Com taxas iguais na origem e na saída, o player dispensa a reamostragem. O Windows permite saída compartilhada ou exclusiva. O Mac usa o Core Audio compartilhado. Se o dispositivo aceitar, aumente a taxa até 384 kHz. Isso não recria detalhes ausentes da gravação.

Seleção automática de taxa e bits até 384 kHz. Na velocidade original com taxas iguais, dispensa a reamostragem. O upsampling usa SoXR de alta precisão. Escolhe uma taxa alta com preferência por 24 bits ou mais e ativa a amostragem suave. Mantém volume, mudo e dispositivo padrão.

![Upsampling HIFI](images/hifi-pt.webp)

### Amostragem suave   4×

Três pontos são calculados entre cada par de amostras. O sinal é reconstruído com 4× a densidade, filtrado e enviado na taxa escolhida.

![Amostragem suave](images/interpolate-pt.webp)

### Simulação de válvulas · Amplificadores clássicos

Escolha entre 79 opções para pré, driver, potência e retificação. Ignore cada estágio ou desligue as válvulas para ouvir o original.

NHA-300B　·　JJ 6SN7 → JJ 6SL7 → Western Electric 300B

28 amplificadores com resposta individual. Realce ativado por padrão, ajustável durante a reprodução e salvo por saída. Drive de 100% e proteção de pico real mantidos. O realce destaca diferenças de timbre. Os modelos aproximam os aparelhos com base em medições, especificações e estimativas.

![Amplificadores clássicos](images/ampmodels-pt.webp)

[Simulação de válvulas](images/tube-pt.webp) · [Escolha o timbre](images/hifi-pt.webp)

### Comparação A/B

Também no HIFI, A e B guardam entradas, saídas, microfones, volume e qualidade. Copiar duplica o grupo ativo. Ao mudar dispositivo ou formato, a reprodução é retomada no mesmo ponto. O mudo geral é mantido.

Ajuste A e copie para B. Iguale o volume e mude só o filtro ou o ampli. Ao mudar de dispositivo ou formato, a reprodução pausa brevemente e volta ao mesmo ponto.

![A/B](images/ab123-pt.webp)

### macOS · Intel · Teste para Mac sem notarização da Apple

[Intel macOS 13.4+ · Teste para Mac sem notarização da Apple](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_1.2.3_macOS_x86_64.zip)

O app usa assinatura ad hoc e não foi notarizado pela Apple. O macOS pode bloquear a primeira abertura. Confira o SHA-256 no site. Se houver bloqueio, guarde o aviso e pare. Mantenha as proteções do sistema ativadas.

Descompacte o ZIP e arraste o 20xinaudio.app inteiro para Aplicativos. Abaixe o volume, adicione uma música local, escolha a saída e os canais esquerdo e direito no roteamento e inicie a reprodução.

O canto e o controle por voz exigem permissão para o microfone. A saída usa o Core Audio compartilhado. Para transmitir, capture o áudio do app ou use um dispositivo de retorno existente. O driver do cabo virtual do Windows não é instalado no Mac. As configurações ficam neste Mac. Baixe no site a atualização para o seu chip.

![macOS · Core Audio](images/mac123-pt.webp)

### Vocais · Seguir voz

Cada microfone pode seguir a voz original ou ajustar a nota pela escala. Timbre e efeitos independentes nos dois microfones. Seguir voz bloqueia a intensidade e restaura o valor manual ao desligar. Transição natural ou afinação rápida. Mais abre o canal do microfone escolhido. Cada microfone pode seguir a voz ou ignorar efeitos. Ajuste voz original, reverberação e eco.

### Windows · Transmita com o cabo 20xin

A instalação e as atualizações do Windows incluem um driver de áudio assinado pela Microsoft. Conecte 20xin output no envio de áudio e selecione 20xin input como microfone no programa de transmissão. Mantenha o dispositivo padrão e não envie o retorno à entrada de música. Pare a reprodução antes de trocar de dispositivo. Use fones, desligue o monitoramento duplicado e verifique a microfonia.

Confira o aviso do driver se o Windows pedir permissão. Há também uma edição portátil.

<details>
<summary><strong>1.2.3 · HIFI / Correções / Player e rotas</strong></summary>

### HIFI

- **Comparação A/B**　Também no HIFI, A e B guardam entradas, saídas, microfones, volume e qualidade. Copiar duplica o grupo ativo. Ao mudar dispositivo ou formato, a reprodução é retomada no mesmo ponto. O mudo geral é mantido.
- **Modo HIFI**　O HIFI ignora mixagem, separação e microfones. Abaixe o amplificador e compare em 1,0× com o mesmo volume.
- **HIFI · Taxa e resolução**　Seleção automática de taxa e bits até 384 kHz. Na velocidade original com taxas iguais, dispensa a reamostragem. O upsampling usa SoXR de alta precisão.
- **Otimizar**　Escolhe uma taxa alta com preferência por 24 bits ou mais e ativa a amostragem suave. Mantém volume, mudo e dispositivo padrão.
- **HIFI · Suavização 4×**　Três pontos intermediários por intervalo recompõem a onda com densidade 4×. Após a filtragem, a saída usa a taxa escolhida.
- **Formato de saída**　4× é a densidade interna. Uma saída de 48 kHz permite reconstrução a 192 kHz. Os bits definem a precisão. O upsampling não recupera detalhes perdidos.
- **Dispositivo e formato**　A saída compartilhada segue o mixer do sistema. A exclusiva automática prioriza a taxa original. No modo manual, escolha taxa e resolução compatíveis.

### Filtros e harmônicos

- **HIFI · Ajuste ao vivo**　Ajuste filtros, H2 e H3 durante a reprodução. No HIFI local de uma fonte, o decodificador faz o processamento e suaviza as mudanças sem reabrir o dispositivo.
- **Filtro digital**　Oito filtros, com fase linear, mínima e passa-altas de 18 Hz. A ajuda compara as curvas e mostra o corte.
- **Referência do filtro**　Fonte mantém o corte original após o upsampling. Saída segue a taxa do dispositivo. O passa-altas de 18 Hz é fixo. Sem filtro, nenhuma opção altera o som.
- **H2 / H3**　H2 e H3 ganham −35, −30 e −25 dBc. Quanto mais perto de 0, mais forte. A referência é um tom em escala cheia. O efeito varia com o nível.
- **Modo harmônico**　28 amplificadores com resposta individual. Realce ativado por padrão, ajustável durante a reprodução e salvo por saída. Drive de 100% e proteção de pico real mantidos.
- **Dither automático**　Ao reduzir para inteiros de 16 ou 24 bits, um leve ruído triangular dispersa a distorção de quantização. Não se adiciona ruído a amostras exatas, silêncio ou aumento da resolução.
- **Margem de nível**　Reduza os dois canais para dar espaço aos picos gerados por filtros e harmônicos. Experimente −1 dB.

### Correções

- **Silenciar**　Corrigido o mudo persistente após desconexão. Só um clique ativa o mudo geral. F12 e a proteção contra microfonia param a reprodução sem alterar o botão.
- **Saída de retorno**　Com uma rota local, tenta retomar uma vez no mesmo dispositivo e ponto. Para se a tentativa falhar ou o dispositivo mudar, sem trocar de alto-falante.
- **Repetir faixa**　Corrigida a repetição com a qualidade aberta. O HIFI em velocidade normal com uma rota mantém o fluxo. Parar atualiza o estado imediatamente.
- **Buffer de áudio**　Corrigida a espera com buffer grande a 384 kHz. A saída compartilhada limpa formatos incompatíveis. Se o formato for recusado, tenta o anterior.
- **Filtros e harmônicos**　A intensidade dos harmônicos reserva margem para picos. Aplique taxa e resolução juntas e continue sem parar várias vezes.
- **Presets**　Corrigida a leitura de rótulos como inteiros nos presets antigos. A/B e ajustes preservados. A voz distingue melhor a mixagem e a faixa.
- **Opinião**　Erros mostram a etapa e o código. O rascunho fica no dispositivo. Reenviar sem alterações usa o mesmo ID para evitar duplicatas.

### Estéreo e faixas por IA

- **Estéreo**　Perfis por dispositivo, ajuste exclusivo, proteção de picos e harmônicos opcionais. Dinâmica melhorada em estéreo, separação por IA e velocidade original.
- **Separação por IA**　Mixagem em ponto flutuante a 48 kHz, proteção de picos e ordem fixa. A transcrição separa vozes e instrumentos, agrupa vibrato e mantém pausas.
- **Mixer**　Voz principal, harmonias e instrumentos são analisados separadamente. Pausas do solo preservadas, pauta simples para guitarra e dupla opcional para teclado. Notas de acordes podem ter durações próprias.
- **Instrumento principal**　As notas do vibrato são agrupadas. A partitura completa é refinada por parte. Menos notas falsas nos trechos rápidos e pausas mantidas no solo automático e no instrumento principal.
- **Anticlip**　A proteção de pico real estima picos entre amostras e reduz os dois canais antes da sobrecarga. Também afeta a exportação.

### Vocais

- **Afinação**　Cada microfone pode seguir a voz original ou ajustar a nota pela escala. Timbre e efeitos independentes nos dois microfones.
- **Seguir voz**　Seguir voz bloqueia a intensidade e restaura o valor manual ao desligar. Transição natural ou afinação rápida. Mais abre o canal do microfone escolhido.
- **Sem efeitos**　Cada microfone pode seguir a voz ou ignorar efeitos. Ajuste voz original, reverberação e eco.
- **Enviar à live**　A instalação e as atualizações incluem um driver assinado pela Microsoft. 20xin output e 20xin input aparecem quando o cabo é ativado.
- **20xin input**　Aplique e inicie a reprodução. Escolha 20xin input como microfone da transmissão e desative o retorno duplicado.
- **Verificar microfonia**　O envio à live identifica o retorno de gravação e bloqueia conexões erradas. Verificação de microfonia, roteamento e cores simplificados.

### Player e rotas

- **Adicionar pasta**　Adicionar ou arrastar uma pasta inclui todas as subpastas. O caminho distingue nomes iguais. F5 adiciona músicas mantendo a ordem atual.
- **Rotas**　Padrão do sistema para entrada de música e saída de monitoração. Múltiplas rotas, detecção de canais repetidos e ciclos e guia inicial de conexões.
- **Qualidade do áudio**　O dither automático vem desligado. Aplique taxa e resolução de uma vez e continue após uma breve pausa. Abra os gráficos pelo monitor ou pela saída de monitoração.
- **Lista de músicas**　Pesquisa, salto pela inicial, forma de onda, menu de velocidade e tema do Ano-Novo Lunar. O atualizador retoma e verifica arquivos grandes em partes.
- **Ajuste por voz**　Modelo vocal integrado, solos melhorados e ordem fixa das faixas. Gráfico de afinação ao vivo. Correções na leitura de predefinições antigas e na seleção de canais por voz.
- **UI**　Escuro clássico · Tinta ao luar · Ano-Novo Lunar · Damasco · Luz polar · Obsidiana e ouro
- **www.20xin.com**　Novas opções de diagnóstico e estatísticas. Os termos de mixagem só são enviados se você optar por compartilhá-los. Site oficial www.20xin.com.

</details>

## Transcrição por parte

Voz principal, harmonias e instrumentos são analisados em separado. O vibrato é agrupado, as pausas do solo são preservadas e a pauta se adapta ao instrumento. Confira os trechos rápidos ou sobrepostos com a gravação.

**EQ dinâmico de 24 bandas · 5 atrasos independentes · 29 canais de mixagem · 80 presets de efeitos**

### Repita o trecho que quer praticar

Pressione A no início e B no fim do trecho. O reprodutor volta ao início e repete a seleção, que aparece na forma de onda e na partitura.

Arraste na partitura ou use “Marcar trecho” e clique no primeiro e no último tempo. Os dois são incluídos.

O reprodutor e a partitura compartilham A e B. Mude a notação, a velocidade ou o sentido sem perder o trecho. Desativar a repetição mantém os pontos. Use “Limpar” ou troque de faixa para removê-los.

A música começa primeiro. O computador identifica batidas, acordes e melodia em segundo plano. À esquerda, escolha entre números e pauta. À direita, navegue pela lista.

**60%–200%** · Clique na partitura para abri-la. Use a roda ou +/− para o zoom, clique em um tempo para ir até ele e pressione Esc para voltar.

Ctrl+F busca por título, arquivo ou iniciais pinyin. Arraste a barra da lista. Embaixo, escolha de 0,3× a 3,0× e navegue pela forma de onda.

- Modelo vocal opcional na partitura completa. Veja a altura e a correção ao cantar. Ordem fixa das pistas, busca e navegação pela forma de onda.
- Cada tempo ocupa uma célula. Um acorde que dura quatro tempos aparece quatro vezes. O vermelho marca o tempo atual, a linha mostra o progresso e o verde indica a próxima troca. A contagem regressiva em segundos acompanha a velocidade e o sentido da reprodução.
- O player estima BPM, compasso, tonalidade e acordes no seu computador. Clique no compasso antes da tonalidade para reagrupar os tempos ou marcar o início do compasso. A correção vale para essa faixa durante a sessão. Andamento livre e arranjos complexos podem afetar a precisão. Pausas e tempos incertos ficam em branco.
- **Atualizações.** O aplicativo procura atualizações ao iniciar e avisa quando há uma nova versão. Você decide quando instalar. Na primeira execução após a atualização, as novidades aparecem no idioma escolhido entre os 11 disponíveis. Para revê-las, acesse **Atualizar → Novidades**. As notas da versão se ajustam ao texto com menos espaço entre os parágrafos.

![Melodia em notação numérica, acordes e forma de onda no reprodutor](images/player-pt.png)

![Ver partitura](images/score-pt.png)

Na partitura completa, escolha Gravação solo para um instrumento ou melodia e partes para conjuntos. O modelo vocal aprimorado está incluído. As músicas ficam no computador. A melodia em conjuntos densos, as pausas e os glissandos rápidos podem ter erros. Compare com a gravação ao praticar.

## Ajustes para fones e caixas de som

| O que você ouve | Como ajustar |
| --- | --- |
| **Graves sem peso** | Reforce os graves com um filtro low shelf. Use o EQ paramétrico para equilibrar o bumbo e o baixo. |
| **Graves que ressoam demais** | Atenue a faixa de ressonância. Controle os picos com EQ dinâmico ou compressão nos graves. |
| **Voz abafada** | Reduza o acúmulo nos médios-graves e ajuste a presença. Após a separação, trate a voz principal de forma independente. |
| **Sibilância e pratos estridentes** | Aplique o de-esser na voz e EQ dinâmico nos agudos. Ajuste o limiar e a atenuação máxima para preservar os sons mais suaves. |
| **Centro vazio nos fones** | Regule o crossfeed, a largura estéreo e o tamanho da imagem sonora para firmar o centro. |
| **Imagem deslocada nas caixas** | Ajuste o atraso dos canais esquerdo e direito a partir da posição de escuta. Alinhe graves, médios e agudos separadamente e centralize os graves. |

Salve uma cena para cada equipamento. Copie A para B e compare o mesmo trecho com volumes percebidos semelhantes. A correção atua no sinal reproduzido. O resultado depende dos transdutores, do encaixe dos fones, da posição das caixas e da acústica.

## Mixagem profissional e masterização

**29 cadeias de processamento independentes** para 24 canais de música, 2 microfones, bus de acompanhamento, bus vocal e master. A separação estima até 24 pistas a partir de um arquivo estéreo. Ouça cada pista em solo, confira vazamentos, atribua funções e bloqueie canais que a mixagem automática deve preservar.

Acompanhe a altura, o desvio e a correção ao cantar. As pistas têm ordem fixa. Ajuste instrumentos, canais ou a imagem geral. O arquivo de revisão recupera apenas os ajustes aplicados.

O HTDemucs separa voz, bateria, baixo, guitarra, piano e outros sons. O YAMNet e as características do áudio ajudam a refinar a separação. São até 24 canais. Sons incertos ficam em Outros.

![Mixer](images/mixer-pt.png) · [Separação por IA](images/route-pt.png)

| Módulo | Funções e faixas de ajuste |
| --- | --- |
| **Mesa de mixagem** | 321 ajustes × 29 cadeias + 16 controles globais = **9.325 valores por cena**. Fader de −48 a +12 dB, ganho de entrada ±18 dB. |
| **EQ dinâmico** | **24 bandas por cadeia**. 24 Hz–20 kHz, Q 0,2–14, ganho ±15 dB em passos de 0,1 dB, faixa dinâmica ±12 dB. |
| **Rotas do EQ** | Estéreo, centro, laterais, esquerdo ou direito. 8 fontes de detecção. Ataque 0,2–160 ms, liberação 10–1.800 ms. |
| **Compressor** | Relação 1:1–20:1, ataque 0,1–250 ms, liberação 8–2.400 ms. Sidechain, compressão paralela, gate e controle de transientes. |
| **Multibanda** | 3 compres&shy;sores indepen&shy;dentes. Cortes de 45–650 Hz e 900 Hz–14,5 kHz. Até 12:1 por banda. |
| **De-esser** | 2,5–14 kHz, atenuação máxima de 18 dB. Monitora&shy;mento da banda de detecção em solo. |
| **Imagem estéreo** | Largura 0–200%, crossfeed 0–80%, graves em mono 0–450 Hz, rotação ±45°. |
| **Atrasos** | 5 controles de atraso para graves, médios, agudos, esquerda e direita. **0–40 ms em passos de 0,05 ms** por controle. |
| **Reverb e eco** | Pré-atraso 0–160 ms, ajuste de RT60 0,15–9 s, eco 10–1.500 ms. |
| **Dois mics** | 16 timbres vocais. Correção individual 0–100%, trans&shy;posição ±5 semitons, ajuste fino ±50 cents. A voz aciona a atenuação seletiva do acompa&shy;nhamento. |
| **Limitador** | Teto de −18 a 0 dB, liberação 10–1.000 ms. |
| **Mix auto** | 26 estilos e 80 presets de efeitos. A troca de estilo substitui a mixagem automática anterior e preserva os ajustes manuais. |
| **Entrada e saída** | Use os dispositivos padrão ou até quatro pares de entrada e quatro de saída. Para transmitir, adicione a saída do cabo virtual e escolha a ponta de gravação como microfone. Há verificação de canais repetidos e loops. WASAPI · 32–384 kHz |
| **Exportar** | WAV PCM de 24 bits, WAV float de 32 bits, FLAC de 24 bits, ALAC, MP3 320 kbps, AAC 256 kbps ou Opus 192 kbps. Salva um novo arquivo e mantém o original. |

[Mixer](images/mixer-pt.png) · [EQ dinâmico](images/dynamic-eq.png) · [Plano de ajustes](images/plan.png) · [Microfones](images/vocals-pt.png)

## Controle por voz e texto offline

Escolha um microfone para comandos ou digite o pedido. O plano mostra o alvo, o valor anterior, o novo valor e o motivo de cada ajuste. Desfaça alterações ou compare A/B.

`mais graves` · `amplie o palco sonoro` · `aproxime a voz`

11 idiomas na interface e 10 no reconhecimento de voz. As duas variantes de escrita chinesa usam mandarim. Os modelos incluídos funcionam no próprio computador. [Exemplos de comandos](VOICE.md)

<details>
<summary><strong>Instalação e privacidade</strong></summary>

Windows 10 / 11 x64, .NET Framework 4.8 e Microsoft Visual C++ x64. O instalador segue o idioma do Windows e usa inglês quando não há uma opção compatível.

No Windows 1.1.18, atualize pelo app ou extraia o ZIP de atualização fora da pasta de instalação. Feche o app, execute updata/update.exe e selecione o 20xinaudio.exe instalado. Para versões anteriores, use o instalador completo.

20xinaudio_setup_Windows_1.2.3.exe · [ZIP de atualização · 1.1.18 → 1.2.3](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_1.2.3_update.zip) · [Código e compilação](https://github.com/20xin/20xin/releases/download/v1.2.3/FFmpeg-source-and-build.zip)

O instalador não tem assinatura Windows Authenticode. Confira o SHA-256 em [SHA256SUMS.txt](https://github.com/20xin/20xin/releases/download/v1.2.3/SHA256SUMS.txt). O aplicativo usa a internet para verificar atualizações e carregar banners. Estatísticas de uso e relatórios de falhas são opcionais.

Compartilhar uso e falhas é opcional. Desative a contagem de anúncios em Diagnóstico. IPs exigem consentimento à parte. Expressões confirmadas são guardadas por 90 dias sem áudio.

</details>

[Componentes](https://learn.microsoft.com/pt-br/cpp/windows/latest-supported-vc-redist) · [Privacidade](PRIVACY.md) · [Licenças](LICENSES.md) · [Relatar problema](https://github.com/20xin/20xin/issues) · [Apoiar](https://www.20xin.com/pt-br/support/)
