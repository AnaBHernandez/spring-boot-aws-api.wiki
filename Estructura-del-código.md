# 📚 Estructura del código

## 📂 Organización del proyecto

<pre>
spring-boot-aws-api/
├── 📂 src/
│   ├── 📂 main/
│   │   ├── 📂 java/
│   │   │   └── 📂 com/anabelen/api/
│   │   │       ├── 📂 controller/
│   │   │       │   └── 📄 ProductController.java
│   │   │       ├── 📂 model/
│   │   │       │   └── 📄 Product.java
│   │   │       ├── 📂 repository/
│   │   │       │   └── 📄 ProductRepository.java
│   │   │       └── 📄 ApiApplication.java
│   │   └── 📂 resources/
│   │       ├── 📂 static/
│   │       │   ├── 📂 css/
│   │       │   │   └── 📄 styles.css
│   │       │   ├── 📂 js/
│   │       │   │   └── 📄 script.js
│   │       │   └── 📄 index.html
│   │       └── 📄 application.properties
├── 📂 .github/
│   └── 📂 workflows/
│       └── 📄 deploy.yml
├── 📄 Dockerfile
└── 📄 README.md
</pre>

---

## 🧩 Componentes principales

### 📊 Modelo (Model)

La clase `Product.java` define la entidad principal con sus atributos y mapeo JPA:

```java
@Entity
public class Product {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String name;
    private String description;
    private Double price;
    private Integer stock;
    
    // Getters y Setters
}