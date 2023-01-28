Website mockup : 
[Figma mockup](https://www.figma.com/file/OfFoygX4mveoUvWu0yLGRW/Gestionnaire-MDP?node-id=0%3A1&t=xIXMrhHSZ6tweOoV-1)

Website map : 
```mermaid
graph TD;
    Landing_page-->Join_page;
    Landing_page-->SignIn_page;
    Join_page-->Dashboard;
    SignIn_page-->Dashboard;
    Dashboard-->Passwords_page;
    Dashboard-->Password_Changer_page;
    Dashboard-->Password_Generator_page;
    Dashboard-->Profile_page;
```

Page Dependency : 
```mermaid
graph TD;
    Landing_page-->style_css;
    Join_page-->form_css;
    SignIn_page-->form_css;
    Landing_page-->components_css;
    Join_page--> components_css;
    SignIn_page--> components_css;
    Dashboard-->dashboard_css;
```

Unresolved Bugs : 
* Get Started Button on Landing Page