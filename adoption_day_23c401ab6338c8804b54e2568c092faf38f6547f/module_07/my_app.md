# 🐾 Adoption Day
By Jessey

Play the tour
{: .avatar_trigger target="app_tour" }

```yaml
face:
  skin: "#ffebcd"
  hair: full
  hair_color: "000000"
  glasses: round
  wear: bow
script:
  - do: read
    say: "Welcome to Adoption Day. Three campuses, and the sky over each one."
  - at: campus_grid
    do: select
    with: Racine
    say: "Pick Racine: the map flies south, and the sky is asked again, for Racine."
  - at: campus_grid
    do: select
    with: Milwaukee
    say: "And back to Milwaukee. Dry and not too hot: the dogs go out."
  - at: menu
    do: open
    with: Author
    say: "I'm Jessey. I built this in one semester, and I created an app that helps shelter staff choose when to walk the dogs."
  - do: read
stories: {}
```
{: .avatar #app_tour size="100" }
```
### 🌦 Walk
**Three campuses, one sky.** Pick a campus: the dogs go out when it is dry.

[Walk](#)
{: .runner src="../module_06/walk.md" bench="true" }

### 🙋 Author
## 💼 Hire me!

[My CV](#)
{: .runner src="../module_01/cv.md" bench="true" }
```
{: .tabs #menu }

<iframe width="560" height="315" src="https://www.youtube.com/embed/JJhUTFANCWE?si=MhfNjsXtkBt1dyIi" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>