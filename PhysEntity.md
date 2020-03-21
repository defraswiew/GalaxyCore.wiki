### PhysEntity
- Класс реализующий физическое представление сетевой сущности, нуждается в инициализации методом Activate() или его перегрузками.

***

### Свойства
`float mass` - масса в кг.
 
`bool isKinematic` - делает объект нечувствительным к внешним силам

`GalaxyVector3 velocity` - линейное ускорение (read only)

`bool useGravity` - влияет ли гравитация на объект
***

### Методы
` void Activate(ColliderBox collider)` - активация физики с использованием ColliderBox 

 ` void Activate(ColliderSphere collider)` - активация физики с использованием ColliderSphere 

` void Activate(ColliderCapsulecollider)` - активация физики с использованием ColliderCapsule

` void AddForсe(GalaxyVector3 vector3)` - приложить силу линейного ускорения
* GalaxyVector3 vector3- направление силы

 
` void AddTorque(GalaxyVector3 vector3)` - приложить силу углового ускорения
* GalaxyVector3 vector3- направление силы

` void ApplyPhys()` - применить результаты физических расчетов к объекту

` void SetPhys()` - применить положение и поворот объекта к физическому представлению

***
Страница редактировалась при актуальной версии ядра 0.5
