# How to install the Input API

This is a quick guide on installing the Input API through the terminal.

## Requirements

Before installing you will need the following:
- Git
- Python
- Pip
- Build (Install with `python -m pip install build`)

## Getting Input API

To get the files to install run:

```shell
git clone https://github.com/TheRedBasic/Input-API/
```

## Preparing Input API for installation

After getting the needed files move into the folder:

```shell
cd Input-API
```

Build the Input API with:

```shell
python -m build
```

## Install

Run the following commands to install:

```shell
cd dist
```

```shell
python -m pip install {Input API wheel file}.whl
```