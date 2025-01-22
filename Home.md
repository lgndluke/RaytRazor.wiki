# RaytRazor Wiki
Stand: 22.01.2025 - Version 0.5.0.51

## Übersicht

1. [Installations-Anleitung](https://github.com/lgndluke/RaytRazor/wiki#installations-anleitung-1)

2. [Bedienungs-Anleitung](https://github.com/lgndluke/RaytRazor/wiki#bedienungs-anleitung)
  
   2.1. [Bereits vorgefertigte 3D-Szene importieren](https://github.com/lgndluke/RaytRazor/wiki#bereits-vorgefertigte-3d-szene-importieren)

   2.2. [Objekt importieren](https://github.com/lgndluke/RaytRazor/wiki#bereits-vorgefertigte-3d-szene-importieren)

   2.3. [Vorschau Raytracen](https://github.com/lgndluke/RaytRazor/wiki#bereits-vorgefertigte-3d-szene-importieren)

   2.4. [3D-Szene exportieren](https://github.com/lgndluke/RaytRazor/wiki#bereits-vorgefertigte-3d-szene-importieren)

3. [3D-Szenen JSON](https://github.com/lgndluke/RaytRazor/wiki#bereits-vorgefertigte-3d-szene-importieren)

   3.1. [3D-Szenen Struktur](https://github.com/lgndluke/RaytRazor/wiki#bereits-vorgefertigte-3d-szene-importieren)

   3.2. [3D-Szenen Beispiel](https://github.com/lgndluke/RaytRazor/wiki#bereits-vorgefertigte-3d-szene-importieren)

## Installations-Anleitung:

1. Die letzte Version des RaytRazor-Projektes [hier](https://github.com/lgndluke/RaytRazor/releases/latest/) herunterladen.

    ![image](https://github.com/user-attachments/assets/848fcc0d-776e-4678-8fdb-a45e11adbe41)


2. Die heruntergeladene .zip-Datei entpacken.

    
    ![image](https://github.com/user-attachments/assets/283286b6-6cf5-4fe1-bc05-7a6cf723cb1e)


3. In den entpackten Ordner navigieren. 

    ![image](https://github.com/user-attachments/assets/a1d64267-b78f-447c-bfbf-24d937d8c8c7)

3. Die 'RaytRazor.exe' Anwendung ausführen.

    
    ![image](https://github.com/user-attachments/assets/35f7a03b-c012-40f7-a8f0-e8a0268b28a3)


    > ⚠️ **Achtung:** <br>
    >
    > Die Anwendung besitzt aktuell noch keine Digitale Signatur! <br>
    > Entsprechend sollte beim Ersten ausführen diese Meldung erscheinen.

    Auf weitere Informationen klicken:

    ![image](https://github.com/user-attachments/assets/b0431884-3b73-496d-b379-8cc4a8b89e13)

    Meldung mit "Trotzdem ausführen" bestätigen:
    
    ![image](https://github.com/user-attachments/assets/94ebe847-6458-467e-ab50-f294f3d90e57)

4. Danach sollte die RaytRazor.exe starten:

    ![image](https://github.com/user-attachments/assets/30bc3de8-d038-405b-8ee8-bc59811a3b11)

## Bedienungs-Anleitung:

### Bereits vorgefertigte 3D-Szene importieren:

1. File > Open anklicken:

    ![image](https://github.com/user-attachments/assets/1a0bf162-42b7-43a9-8a3f-8e90df3a1b1c)

2. In das RaytRazor Verzeichnis navigieren und eine im Verzeichnis "Scenes" abgelegte Szene öffnen:

    ![image](https://github.com/user-attachments/assets/c7497d4e-26e8-483d-be23-777ab36e7344)

3. Die Anwendung sollte nun die entsprechenden Komponenten importiert haben:

    ![image](https://github.com/user-attachments/assets/79075689-fde3-4021-9549-4c03e5a63b6a)

### Objekt importieren:

1. Add > Object anklicken:

    ![image](https://github.com/user-attachments/assets/481af96e-1f40-44fa-a6be-acdcca0d2139)

2. Im sich öffnenden Explorer-Fenster in das "assets" Verzeichnis navigieren:

    ![image](https://github.com/user-attachments/assets/2adb2ef4-0345-4690-a382-ff54d5f38310)

3. Beliebige .obj Datei aus dem "assets" Verzeichnis auswählen:

    ![image](https://github.com/user-attachments/assets/fe2ed8c6-224c-449d-9db5-c2ffda5ec3a1)

4. Entsprechende .mtl Datei zu dem Objekt im nächsten Explorer-Fenster auswählen:

    ![image](https://github.com/user-attachments/assets/6cec6a3e-0b15-4394-a957-a3493d37f0eb)

5. Im Component-Tree das eingefügte Objekt auswählen:

    ![image](https://github.com/user-attachments/assets/65e3a190-0328-406b-b0cf-f7e517e2ff72)

6. Attribute entsprechend anpassen:

    ![image](https://github.com/user-attachments/assets/56965389-3040-4948-96b4-c621667c1b47)

### Vorschau Raytracen:

1. Am Slider die Qualität des Ausgabe-Bildes festlegen:

    ![image](https://github.com/user-attachments/assets/0c991ee4-1fd3-4c42-b51a-533ac69a1c76)

2. Raytrace-Preview anklicken:

    ![image](https://github.com/user-attachments/assets/2a07cb02-166a-4e32-b48b-fd741d0ab2d8)

3. Warten, bis sich neu geöffnetes Fenster ein Bild anzeigt:

   > ⚠️ **ACHTUNG:** <br>
   >
   > Dieser Prozess kann je nach komplexität der Szene, sowie der Leistung eigenen Prozessors sehr lange dauern. <br>
   > **In sehr extremen Fällen kann die Renderzeit sogar 15 Minuten und mehr betragen!** <br>

   Während des Raytracing-Prozesses: 
   
   ![image](https://github.com/user-attachments/assets/e803da30-7a35-4b47-86d1-9b24b246bd64)

   Sobald der Raytracing-Process fertig ist:

   ![image](https://github.com/user-attachments/assets/2ae9d2b3-cdc4-476c-bf33-ffdc0a233a23)

4. Das Ausgabe-Bild wird automatisch als Bitmap im RaytRazor Verzeichnis gespeichert:

    > ⚠️ **ACHTUNG:** <br>
    >
    > Sollte das Bild nicht manuell umbenannt werden wird es beim nächsten abgeschlossenen <br>
    > Raytracing-Prozess von dessen Ausgabe-Bild überschrieben! <br>

    ![image](https://github.com/user-attachments/assets/ffc8872b-cbf4-467d-b88f-ee99d5883b70)

5. Dieses Ausgabe Bild kann unter Windows ganz normal geöffnet werden:

    ![image](https://github.com/user-attachments/assets/195264ef-63a7-44e2-acf0-54b689b3f566)

### 3D-Szene exportieren:

1. File > Save anklicken:

    ![image](https://github.com/user-attachments/assets/ed08f05f-abbc-40fb-8dd6-a032341945ee)

2. Im sich öffnenden Fenster auswählen wo die Datei gespeichert werden soll und mit "OK" bestätigen:

    ![image](https://github.com/user-attachments/assets/b1d0c17c-a0c1-41a9-b8d6-36b1e20266c6)

3. Die Szene wurde entsprechend exportiert:

    > ⚠️ **ACHTUNG:** <br>
    >
    > Die exportierte Szene wird statisch immer als "Szene1.json" exportiert. <br>
    > Für den Fall der Fälle sollte eine Szene nach dem exportieren manuell umbenannt werden! <br>

    ![image](https://github.com/user-attachments/assets/c1b16add-5883-4c09-9f24-f26d627dde76)

4. Die Szene kann nun zukünftig wie oben beschrieben importiert werden 😄

## 3D-Szenen JSON:

### 3D-Szenen JSON Struktur:

> 📝 **Hinweis:** <br>
> Die 3D-Szenen JSON Struktur wurde mit den anderen Gruppen des Software-Projekts abgestimmt und entworfen. <br>
> Hauptsächlich war die Gruppe WIFSurvivors mit beteiligt: [WIFSurvivors JSON Wiki](https://github.com/WIFSurvivors/Raytracer/wiki/JSON-scene-description)

1. "renderentity" spiegelt ein zu renderndes Objekt wieder.
2. "lightentity" spiegelt eine Lichtquelle wieder.
3. "cameraentity" spiegelt die zu verwendende Kamera wieder.

### Beispiel: [01_Chess_Teapot_Demo](https://github.com/lgndluke/RaytRazor/blob/main/3.%20Software/3.1%20Source/RaytRazor/resources/scenes/01_Chess_Teapot_Demo.json)

```json
{
  "renderentity": [
    {
      "name": "Chess-Teapot",
      "uuid": "63c45451-2a3b-4454-a54d-0242c2d68ee3",
      "Translation": {
        "position": {
          "x": 0,
          "y": 0,
          "z": 0
        },
        "rotation": {
          "x": 0,
          "y": 0,
          "z": 0
        },
        "scale": {
          "x": 1,
          "y": 1,
          "z": 1
        }
      },
      "components": {
        "RenderComponent": {
          "objUUID": "4213aa10-c3f3-4505-a257-ea52d89beb6f",
          "matUUID": "455cb61c-7974-4484-ac7e-85a7a0a58622"
        }
      }
    }
  ],
  "lightentity": [
    {
      "name": "Light-1",
      "uuid": "b7d03d91-52ad-49b2-8c48-cd6a7e9ae822",
      "Translation": {
        "position": {
          "x": -250,
          "y": 250,
          "z": 0
        }
      },
      "components": {
        "LightComponent": {
          "intensity": 0.7,
          "color": {
            "r": 0,
            "g": 0,
            "b": 255
          }
        }
      }
    },
    {
      "name": "Light-2",
      "uuid": "abbea383-81e9-4f72-a351-a40a4cce4de8",
      "Translation": {
        "position": {
          "x": 250,
          "y": 250,
          "z": 0
        }
      },
      "components": {
        "LightComponent": {
          "intensity": 0.3,
          "color": {
            "r": 255,
            "g": 0,
            "b": 0
          }
        }
      }
    }
  ],
  "cameraentity": [
    {
      "name": "Camera",
      "uuid": "163fe421-7c52-41f4-a2b8-7cb77f88566f",
      "Translation": {
        "position": {
          "x": 10,
          "y": 250,
          "z": 400
        },
        "rotation": {
          "x": -35,
          "y": 0,
          "z": 0
        }
      },
      "components": {
        "CameraComponent": {
          "fov": 60,
          "aspectRatio": 1.77,
          "nearClip": 0.1,
          "farClip": 10000
        }
      }
    }
  ],
  "resources": [
    {
      "uuid": "4213aa10-c3f3-4505-a257-ea52d89beb6f",
      "type": "obj",
      "path": ".\\assets\\miscellaneous\\miscellaneous\\processor\\cpu.obj"
    },
    {
      "uuid": "455cb61c-7974-4484-ac7e-85a7a0a58622",
      "type": "mat",
      "path": ".\\assets\\miscellaneous\\miscellaneous\\processor\\processor.mtl"
    }
  ],
  "metadata": {
    "backgroundColor": [0.1, 0.1, 0.1],
    "globalIllumination": true,
    "renderMode": "pathtracing",
    "maxDepth": 5,
    "samplesPerPixel": 100
  }
}
```
