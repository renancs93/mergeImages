# Merge Images

Script em Python de junção de imagens.

O projeto contém dois scripts:

- `script_mergeImage.py` — permite definir uma imagem de fundo padrão e passar um diretório contendo várias imagens; será gerada uma nova imagem editada para cada item encontrado no diretório listado.
- `script_mergeLogo.py` — redimensiona as imagens de um diretório e adiciona um logo em uma das posições da imagem.

Obs: os scripts contêm variáveis com dimensões padrões (no `script_mergeImage.py`, `SIZE_IMG_BACKGROUND` e os tamanhos base para imagens horizontal `BASE_HORIZ` e vertical `BASE_VERT`; no `script_mergeLogo.py`, `BASE_HORIZ`, `BASE_VERT`, `BASE_MARGEM` e os tamanhos de logo). Se for necessário, atualize de acordo com a necessidade.

- Requisitos:
  - Python
  - Pillow (pip install Pillow)
  - tqdm (pip install tqdm)
  - pillow-heif (pip install pillow-heif)

Também é possível instalar as versões registradas em `requirements.txt`:

```bash
pip install -r requirements.txt
```

## `script_mergeImage.py` (imagem sobre fundo/moldura)

Modelo:

```bash
python script_mergeImage.py [diretorio de imagens] [img de fundo] [diretorio de destino --opcional]
```

Exemplo:

```bash
python script_mergeImage.py imagens/ moldura/Fundo_Logo.png
```

Se o diretório de destino não for informado, as imagens editadas são salvas em `editadas/`. Exemplos de fundo estão na pasta `moldura/`.

## `script_mergeLogo.py` (logo sobre imagem)

Modelo:

```bash
python script_mergeLogo.py [diretorio de imagens] [img do logo] [posicao do logo --opcional: LT, LB, RB, RT] [diretorio de destino --opcional]
```

Exemplo:

```bash
python script_mergeLogo.py imagens/ logos/logo_sjb_branco.png RB
```

As posições são: `LT` (superior esquerdo), `LB` (inferior esquerdo), `RB` (inferior direito) e `RT` (superior direito). Sem posição informada, o padrão do script é a inferior direita. Se o diretório de destino não for informado, as imagens editadas são salvas em `editadas/`. Exemplos de logo estão na pasta `logos/`.

## `utilities/util.py`

Módulo compartilhado pelos dois scripts, com:

- `is_valid_image` — valida as extensões de imagem aceitas (`.png`, `.jpg`, `.jpeg` e `.heic`)
- `is_vertical_image` — verifica se a imagem é vertical
- `get_image_dimensions` — retorna as dimensões da imagem considerando a orientação EXIF
- `need_rotate` — ajusta a rotação da imagem a partir dos dados EXIF

## Resultados:

<div align="center">
  Imagem Original:
  <div>
    <img src="https://github.com/renancs93/mergeImages/blob/master/screenshots/897d27fc262f890552a3f404ff2b4c28_orig.png" width="50%" title="imagem original">
  </div>
  <hr>
  Imagem Editada:
  <div>
    <img src="https://github.com/renancs93/mergeImages/blob/master/screenshots/897d27fc262f890552a3f404ff2b4c28.png" width="50%" title="imagem editada">
  </div>
</div>
