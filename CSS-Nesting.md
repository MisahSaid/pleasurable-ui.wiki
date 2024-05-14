# Intro
Als een van onze code afspraken hebben we besproken om css nesting te gaan gebruiken. Aangezien ik dat nog niet eerder heb gebruikt, vertel ik mijn process, denkwijze en hoe ik het toepas! 

## Stap 1, kennis maken met css nesting
"The CSS nesting module defines a syntax for nesting selectors, providing the ability to nest one style rule inside another, with the selector of the child rule relative to the selector of the parent rule."

Dit betekent eigenlijk dat met css nesting je een regel aanhoudt, de regels van css nesting. Hiermee kun je meerdere regels code schrijven in elkaar met de selector of the child....

Voorbeeld:
Met HTML
```html
<div class="parent">
    <div class="child">
        <!-- Content -->
    </div>
</div>

```

Met css zonder nesting:
```css
.parent .child {
    /* Styles for child */
}
```

Met css nesting:
```css
.parent {
    /* Styles for parent */
    
    .child {
        /* Styles for child */
    }
}
```
Dus eigenlijk maak je met CSS nesting je code structuur zoals je zou doen in HTML, dit is voor vele ook veel makkelijker leesbaar. 
Dit betekent dat je ook de code niet hoeft te herhalen, wanneer een een .child met een .parent wilt gaan stijlen.

"thereby decreasing the amount of data downloaded by users." --> plus punten voor performance! 





