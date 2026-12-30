# Carbonara

Carbonara is a visual editor for organizing information into hierarchies. Use it to map topics, plan projects, organize learning materials, or show relationships between categories and items. It can also help organize product data, knowledge bases, and content for AI pipelines. It supports up to five layers, English and Thai names, and Excel workbooks.

![Carbonara showing a sample hierarchy](Screenshot_Carbonara.png)

## Install

Install Python 3 and download or clone this repository. Open a terminal in the Carbonara folder, then install the requirements:

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

On Windows, use these commands instead:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Start the app

From the Carbonara folder, run:

```sh
.venv/bin/python server.py
```

On Windows, run `.\.venv\Scripts\python.exe server.py` instead. The app opens in your browser. If it does not, visit [http://127.0.0.1:8766/](http://127.0.0.1:8766/). Leave the terminal open while using the app; press **Ctrl+C** there to stop it.

The sample hierarchy opens on first use. After that, Carbonara reopens the workbook you last opened or saved.

## Use Carbonara

1. Explore the sample, select **New** for an empty hierarchy, or select **Open** and choose a workbook. Use **Up** to browse the parent folder or **Hierarchy folder** to return to Carbonara's default folder. **Enter a path** accepts a full folder or workbook path. The GitHub Pages version opens your device's file picker.
2. Rename layers or change their colors. Add or remove layers as needed.
3. Select **Add item** and enter an English name. Thai names, definitions, and remarks are optional.
4. Connect active items below the first layer to a parent in the preceding layer using the item editor or **Connect**. Drag an item within a layer to reorder it, or drag it to another layer to move it and disconnect its existing links. Reconnect any affected active items before saving.
5. Use **Mode** to switch to a compact view, **Name** to switch languages, and the zoom and collapse controls to explore the board.

## Create or edit a workbook in Excel

Select **Download template** for a blank workbook with three layers. Add items to the layer sheets. Each item needs an `id` and an English name. For an active item below the first layer, enter its parent's ID in `parent_id`.

The `summary` sheet starts with `item_id` and puts the Thai and English names together for each layer. The blank template uses `Layer1_th`, `Layer1_en`, `Layer2_th`, `Layer2_en`, `Layer3_th`, and `Layer3_en`. Saving or downloading the hierarchy from Carbonara rebuilds the summary from the layer sheets. Carbonara can also open older summaries that group columns by language.

Keep the `summary` and hidden `_hierarchy` sheets. If you rename a layer tab in Excel, update its name in the `layer` column on `_hierarchy` and in both corresponding `summary` headers. Carbonara updates all three when you rename a layer in the app and save.

## Save your work

Select **Save** and confirm. A new hierarchy is saved as an Excel workbook in the `hierarchy` folder; an opened workbook is updated in its original location. Use **New** before saving if you want a separate file rather than overwriting the sample or another open workbook. Close the workbook in Excel if it is locked.

## Contact

Email: [chaiwat.nati@gmail.com](mailto:chaiwat.nati@gmail.com)
