# Scripts e Código

O projeto utiliza dois scripts em C#, pensados para serem **genéricos e
reutilizáveis** — ou seja, o mesmo par de scripts serve para os quatro
tipos de luz, mudando apenas os valores configurados no Inspector de cada
objeto, sem precisar duplicar código.


## Script 1 — `LightConfigToggler.cs`

Este script fica anexado **no mesmo GameObject que contém o componente
`Light`** (o abajur, a luminária, a TV ou a luz direcional da cena).

```csharp
using UnityEngine;

[RequireComponent(typeof(Light))]
public class LightConfigToggler : MonoBehaviour
{
    [Header("Referência")]
    [SerializeField] private Light targetLight;

    [Header("Configuração A")]
    [SerializeField] private float intensityA = 1.5f;
    [SerializeField] private Color colorA = Color.white;
    [SerializeField] private float rangeA = 5f;
    [SerializeField] private float spotAngleA = 30f;

    [Header("Configuração B")]
    [SerializeField] private float intensityB = 0.2f;
    [SerializeField] private Color colorB = new Color(0.6f, 0.7f, 1f);
    [SerializeField] private float rangeB = 8f;
    [SerializeField] private float spotAngleB = 90f;

    private bool usandoConfigA = true;

    private void Awake()
    {
        if (targetLight == null)
            targetLight = GetComponent<Light>();

        AplicarConfigA();
    }

    public void ToggleLight()
    {
        if (usandoConfigA)
            AplicarConfigB();
        else
            AplicarConfigA();

        usandoConfigA = !usandoConfigA;
    }

    public void AplicarConfigA()
    {
        targetLight.intensity = intensityA;
        targetLight.color = colorA;

        if (targetLight.type == LightType.Point || targetLight.type == LightType.Spot)
            targetLight.range = rangeA;

        if (targetLight.type == LightType.Spot)
            targetLight.spotAngle = spotAngleA;
    }

    public void AplicarConfigB()
    {
        targetLight.intensity = intensityB;
        targetLight.color = colorB;

        if (targetLight.type == LightType.Point || targetLight.type == LightType.Spot)
            targetLight.range = rangeB;

        if (targetLight.type == LightType.Spot)
            targetLight.spotAngle = spotAngleB;
    }
}
```

### Explicação linha a linha

- **`[RequireComponent(typeof(Light))]`** — garante que este script só possa
  ser adicionado a um GameObject que já tenha (ou receba automaticamente)
  um componente `Light`. Evita erros de referência nula.

- **Campos `[SerializeField]`** — todos os valores das duas configurações
  ficam expostos no Inspector do Unity, para que cada luz (Directional,
  Point, Spot, Area) tenha seus próprios números sem precisar editar
  código. É aqui que preenchemos os valores documentados nas páginas de
  cada tipo de luz.

- **`intensityA/B` e `colorA/B`** — comuns a todos os tipos de luz;
  controlam o brilho e a cor emitida.

- **`rangeA/B`** — só faz sentido para `Point` e `Spot` Light (o alcance da
  luz); por isso só é aplicado quando `targetLight.type` é um desses dois.

- **`spotAngleA/B`** — só existe em `Spot Light` (a abertura do cone de
  luz, em graus); aplicado apenas quando `targetLight.type == LightType.Spot`.

- **`Awake()`** — roda assim que a cena carrega. Garante que a luz sempre
  comece na Configuração A, e busca automaticamente o componente `Light`
  caso o campo não tenha sido preenchido manualmente no Inspector.

- **`ToggleLight()`** — método público, chamado de fora (pelo script de
  interação). Verifica em qual configuração a luz está atualmente (`bool
  usandoConfigA`) e aplica a outra, invertendo o estado.

- **`AplicarConfigA()` / `AplicarConfigB()`** — métodos que efetivamente
  escrevem os valores no componente `Light`. Foram deixados públicos e
  separados do `ToggleLight()` para permitir, se necessário, forçar uma
  configuração específica (por exemplo, resetar a cena sempre pra
  Configuração A).

---

## Script 2 — `InteractableLightSwitch.cs`

Este script fica no **objeto que o jogador clica/olha** (o abajur em si, a
TV, o botão da cama, a luminária) — não necessariamente o mesmo objeto que
tem a `Light` (por exemplo, o interruptor pode ser um objeto separado na
parede, referenciando a luz do abajur).

```csharp
using UnityEngine;

public class InteractableLightSwitch : MonoBehaviour
{
    [Tooltip("Arraste aqui o objeto que tem o LightConfigToggler")]
    [SerializeField] private LightConfigToggler lightToggler;

    [SerializeField] private KeyCode teclaInteracao = KeyCode.E;
    [SerializeField] private float distanciaInteracao = 3f;

    private Camera playerCamera;

    private void Start()
    {
        playerCamera = Camera.main;
    }

    private void Update()
    {
        if (Input.GetKeyDown(teclaInteracao))
        {
            VerificarInteracao();
        }
    }

    private void VerificarInteracao()
    {
        Ray ray = new Ray(playerCamera.transform.position, playerCamera.transform.forward);

        if (Physics.Raycast(ray, out RaycastHit hit, distanciaInteracao))
        {
            if (hit.transform == transform)
            {
                lightToggler.ToggleLight();
            }
        }
    }
}
```

### Explicação linha a linha

- **`lightToggler`** — referência arrastada manualmente no Inspector,
  apontando para o `LightConfigToggler` da luz que este objeto controla.
  Essa referência é o que conecta "o que o jogador clicou" com "qual luz
  deve mudar".

- **`teclaInteracao`** — tecla usada para interagir (padrão `E`), exposta
  no Inspector caso queira trocar por outra tecla.

- **`distanciaInteracao`** — distância máxima (em metros) que o jogador
  pode estar do objeto para conseguir interagir com ele.

- **`Start()`** — pega a câmera principal da cena (a câmera do Mini First
  Person Controller) uma única vez, evitando buscar isso repetidamente a
  cada frame.

- **`Update()`** — roda a cada frame, verificando se a tecla de interação
  foi pressionada **naquele frame específico** (`GetKeyDown`, e não
  `GetKey`, para não disparar múltiplas vezes enquanto o botão fica
  pressionado).

- **`VerificarInteracao()`** — o núcleo da lógica:
  - Cria um `Ray` (raio invisível) partindo da posição da câmera, na
    direção para onde o jogador está olhando (`camera.transform.forward`).
  - `Physics.Raycast(...)` verifica se esse raio atinge algum `Collider`
    dentro da `distanciaInteracao`.
  - Se o objeto atingido pelo raio (`hit.transform`) for **exatamente este
    GameObject** (`transform`), significa que o jogador está olhando para
    o objeto certo — então chamamos `lightToggler.ToggleLight()`, que
    executa a troca de configuração no script 1.
