# Analyseren
In de analysefase ben ik begonnen met het genereren van een Creative coding promt via: https://conceptroulette.fdnd.nl/#
Het prompt dat ik genereerde was "Comical ballenbak bubblegum cursor effect."

![image](https://github.com/WesleySchorel/back-to-static-creative-coding/assets/112857487/0dd039fd-cf7e-4d08-88ce-a76571da8e62)

Ik ben gaan onderzoeken wat deze prompt betekende. Ik kwam op veel verschillende ballenbakken die kauwgom gekleurd waren.

## Ontwerpen
Tijdens de ontwerpfase heb ik een moodboard gemaakt en een paar schetsen op papier getekent.

### Moodboard
Ik heb een moodboard gemaakt zodat ik een beter overzicht had over de stijl. Hier heb ik inspiratie uitgehaald voor mijn ontwerp.

![Schermafbeelding 2023-12-08 112436](https://github.com/WesleySchorel/back-to-static-creative-coding/assets/112857487/4e8e8c11-82ad-474a-bcd9-86250a67bc77)

## Bouwen
Tijdens de bouwfase heb ik de "kauwgomballen/ballenbak ballen" geanimeerd. Als er één op het scherm verschijnt stuitert de bal tot hij weer verdwijnt van het scherm.

```css
    @keyframes bounce {
      0%, 25%, 50%, 75%, 100% {
        transform: translateY(0);
      }
      12.5% {
        transform: translateY(-20px);
      }
      37.5% {
        transform: translateY(-30px);
      }
      62.5% {
        transform: translateY(-20px);
      }
      87.5% {
        transform: translateY(-10px);
      }
    }

    @keyframes rotate {
      0% {
        transform: rotate(0deg);
      }
      100% {
        transform: rotate(360deg);
      }
    }
```

## Presenteren
Ik heb vrijdag een presentatie gegeven van mijn creative coding concept.

https://github.com/WesleySchorel/back-to-static-creative-coding/assets/112857487/1e152499-161e-4cd8-8ede-dcf89229e8c9





