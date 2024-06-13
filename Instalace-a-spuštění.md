# Instalace a spuštění

Tato stránka vás provede procesem instalace a spuštění hry Skyrim: Clash of Heroes.

## Požadavky

- Python 3.6 nebo novější
- Tkinter
- Pygame
- JSON

## Kroky k instalaci

1. Naklonujte tento repozitář na svůj počítač:
    ```bash
    git clone https://github.com/Montikks/skyrim-clash-of-heroes.git
    ```
2. Otevřete terminál a přejděte do adresáře s hrou:
    ```bash
    cd skyrim-clash-of-heroes
    ```
3. Vytvořte virtuální prostředí a aktivujte jej:
    ```bash
    python -m venv venv
    source venv/bin/activate  # Na Windows použijte `venv\Scripts\activate`
    ```
4. Nainstalujte potřebné závislosti:
    ```bash
    pip install -r requirements.txt
    ```
5. Spusťte hru:
    ```bash
    python main.py
    ```

Pokud narazíte na jakékoli problémy během instalace nebo spuštění, neváhejte se obrátit na nás pomocí sekce Issues.
