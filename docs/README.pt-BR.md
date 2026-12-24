# <img src="images/brain.svg" width="34" height="34" alt=""> 20xinaudio

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · **Português (Brasil)** · [Italiano](README.it.md) · [Русский](README.ru.md)

**Som melhor em fones e caixas de som de baixo custo**

O 20xinaudio é um reprodutor de música gratuito para Windows com mesa de mixagem em tempo real. Permite controlar graves embolados, destacar a voz, suavizar agudos e melhorar a imagem estéreo em fones, caixas de mesa e sistemas de som. Profissionais de mixagem também podem separar uma gravação estéreo em partes e trabalhar cada uma delas.

**EQ dinâmico de 24 bandas · 5 atrasos independentes · 29 canais de mixagem · 80 presets de efeitos**

Windows 10 / 11 x64 · [Instalador](https://github.com/20xin/20xin/releases/download/v1.1.17/20xinaudio_setup_Windows_1.1.17.exe) · [ZIP portátil](https://github.com/20xin/20xin/releases/download/v1.1.17/20xinaudio_1.1.17_Windows_x64.zip) · [Versões](https://github.com/20xin/20xin/releases/latest) · [Site oficial](https://www.2j8.com/pt-br/)

## 1.1.17 · Piano em dois registros e início mais rápido

Na tela cheia, escolha Piano à esquerda da notação numérica. As duas linhas seguem o mesmo pulso e as notas simultâneas ficam empilhadas. A partitura é atualizada após o início da música, usando as partes separadas. O registro é estimado pela altura da nota, sem indicar a mão que toca. Arpejos rápidos e mixagens densas podem gerar omissões.

Música e efeitos de bus têm prioridade. Separação e transcrição rodam em segundo plano. Com solo ou mudo, o player aguarda a separação. Ajuste por nome ou grupo, como “Abaixe todas as cordas”. A amplitude vertical ficou mais pronunciada.

### Repita o trecho que quer praticar

Pressione A no início e B no fim do trecho. O reprodutor volta ao início e repete a seleção, que aparece na forma de onda e na partitura.

Arraste na partitura ou use “Marcar trecho” e clique no primeiro e no último tempo. Os dois são incluídos.

O reprodutor e a partitura compartilham A e B. Mude a notação, a velocidade ou o sentido sem perder o trecho. Desativar a repetição mantém os pontos. Use “Limpar” ou troque de faixa para removê-los.

A música começa primeiro. O computador identifica batidas, acordes e melodia em segundo plano. À esquerda, escolha entre números e pauta. À direita, navegue pela lista.

**60%–200%** · Clique na partitura para abri-la. Use a roda ou +/− para o zoom, clique em um tempo para ir até ele e pressione Esc para voltar.

Reduza a velocidade de um solo de guitarra para 0,7× para ouvir cada nota e volte aos poucos à velocidade original. O controle deslizante vai de **0,3× a 3,0×** em passos de **0,1×**, sem alterar o tom.

- **Reprodução reversa e entrada gradual.** Alterne entre a reprodução normal e a inversa. Ao pressionar reproduzir ou retomar, o volume sobe suavemente até o nível escolhido em um segundo.
- Cada tempo ocupa uma célula. Um acorde que dura quatro tempos aparece quatro vezes. O vermelho marca o tempo atual, a linha mostra o progresso e o verde indica a próxima troca. A contagem regressiva em segundos acompanha a velocidade e o sentido da reprodução.
- O player estima BPM, compasso, tonalidade e acordes no seu computador. Clique no compasso antes da tonalidade para reagrupar os tempos ou marcar o início do compasso. A correção vale para essa faixa durante a sessão. Andamento livre e arranjos complexos podem afetar a precisão. Pausas e tempos incertos ficam em branco.
- **Atualizações.** O aplicativo procura atualizações ao iniciar e avisa quando há uma nova versão. Você decide quando instalar. Na primeira execução após a atualização, as novidades aparecem no idioma escolhido entre os 11 disponíveis. Para revê-las, acesse **Atualizar → Novidades**. As notas da versão se ajustam ao texto com menos espaço entre os parágrafos.

![Melodia em notação numérica, acordes e forma de onda no reprodutor](images/player-pt.png)

![Leia os dois registros juntos](images/score-pt.png)

O novo modelo usa partes isoladas e ataques. A voz tem oito posições por tempo. Mixagens densas ainda podem gerar erros.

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

Experimente “Aumente um pouco as guitarras”, “Aproxime o violino” ou “Abaixe todas as cordas”. As pistas bloqueadas mantêm os ajustes. Filtros de elevação independentes preservam os graves. A percepção de altura varia conforme a pessoa e os fones.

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
| **Entrada e saída** | Player, interface de áudio ou loopback do sistema. WASAPI compar&shy;tilhado ou exclusivo. Processa&shy;mento em ponto flutuante a 48 kHz, com upsampling até 384 kHz / 32 bits em equipa&shy;mentos compatíveis. |
| **Exportar** | WAV PCM de 24 bits, WAV float de 32 bits, FLAC de 24 bits, ALAC, MP3 320 kbps, AAC 256 kbps ou Opus 192 kbps. Salva um novo arquivo e mantém o original. |

[Mixer](images/mixer-pt.png) · [EQ dinâmico](images/dynamic-eq.png) · [Plano de ajustes](images/plan.png) · [Microfones](images/vocals-pt.png)

## Controle por voz e texto offline

Escolha um microfone para comandos ou digite o pedido. O plano mostra o alvo, o valor anterior, o novo valor e o motivo de cada ajuste. Desfaça alterações ou compare A/B.

`mais graves` · `amplie o palco sonoro` · `aproxime a voz`

11 idiomas na interface e 10 no reconhecimento de voz. As duas variantes de escrita chinesa usam mandarim. Os modelos incluídos funcionam no próprio computador. [Exemplos de comandos](VOICE.md)

<details>
<summary><strong>Instalação e privacidade</strong></summary>

Windows 10 / 11 x64, .NET Framework 4.8 e Microsoft Visual C++ x64. O instalador segue o idioma do Windows e usa inglês quando não há uma opção compatível.

Na versão 1.1.10, 1.1.11, 1.1.12, 1.1.13, 1.1.14, 1.1.15 ou 1.1.16, selecione **Atualizar → Baixar** e escolha quando instalar após a verificação. Na versão 1.1.9 ou anterior, feche o aplicativo e execute o instalador completo `20xinaudio_setup_Windows_1.1.17.exe`. O aplicativo instalado continua com o nome `20xinaudio.exe`. Para usar a versão portátil, extraia todo o ZIP.

O instalador não tem assinatura Windows Authenticode. Confira o SHA-256 em [SHA256SUMS.txt](https://github.com/20xin/20xin/releases/download/v1.1.17/SHA256SUMS.txt). O aplicativo usa a internet para verificar atualizações e carregar banners. Estatísticas de uso e relatórios de falhas são opcionais.

</details>

[Componentes](https://learn.microsoft.com/pt-br/cpp/windows/latest-supported-vc-redist) · [Privacidade](PRIVACY.md) · [Licenças](LICENSES.md) · [Relatar problema](https://github.com/20xin/20xin/issues) · [Apoiar](https://www.2j8.com/pt-br/support/)
