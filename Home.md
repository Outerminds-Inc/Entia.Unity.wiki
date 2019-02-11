[entia]:https://github.com/outerminds/Entia
[unity]:https://unity3d.com/
[roslyn]:https://en.wikipedia.org/wiki/.NET_Compiler_Platform
[ecs]:https://en.wikipedia.org/wiki/Entity%E2%80%93component%E2%80%93system
[net-standard]:https://docs.microsoft.com/en-us/dotnet/standard/net-standard
[net-core]:https://dotnet.microsoft.com/download
[logo]:https://github.com/outerminds/Entia/blob/master/Resources/Logo.png
[releases]:https://github.com/outerminds/Entia.Unity/releases
[wiki]:https://github.com/outerminds/Entia.Unity/wiki
[wiki/controller]:https://github.com/outerminds/Entia.Unity/wiki/Controller
[wiki/component]:https://github.com/outerminds/Entia/wiki/Component
[wiki/system]:https://github.com/outerminds/Entia/wiki/System
[wiki/resource]:https://github.com/outerminds/Entia/wiki/Resource
[tutorial/plugins]:https://github.com/outerminds/Entia.Unity/blob/master/Resources/Plugins.png
[tutorial/step1]:https://github.com/outerminds/Entia.Unity/blob/master/Resources/Step1.png
[documentation]:./
# ![Entia.Unity][logo]

**Entia.Unity** is a full integration of the [**Entia**][entia] framework for the Unity game engine. It consists of a code generator, inspectors, templates, tools and other conveniences that make the usage of the framework simple and accessible to Unity developers.

_[**Entia**][entia] is a free, open-source, data-oriented, highly performant, parallelizable and extensible [**E**ntity-**C**omponent-**S**ystem (**ECS**)][ecs] framework written in C# especially for game development. It takes advantage of the latest C#7+ features to represent state exclusively with contiguous structs. No indirection, no boxing, no garbage collection and no cache misses. See [**Entia**][entia]._

#### [:inbox_tray: Download][releases]
#### Entia.Unity requires version 2018.3+ of the [Unity][unity] game engine.
___

### Content
- [Installation](#installation)
- [Getting Started](#getting-started)
- [References](#references)
- [Generator](#generator)
- [Wiki][wiki]
___

# Installation
- [Download][releases] the most recent stable version of Entia.Unity.
- Extract the content of the _zip_ file in a _Plugins_ folder in your Unity project (ex: _Project/Assets/Plugins/Entia/_).

![][tutorial/plugins]
- Ensure that you have a _[.Net Core Runtime][net-core]_ with version 2.0+ (required for the code generator to work).
- Optionally install the Visual Studio extension _Entia.Analyze.vsix_ to get _Entia_ specific code analysis.
- For more details, please consult the [wiki][wiki].
___

# Getting Started
- Define a couple [components][wiki/component].
```csharp
using Entia;

namespace Components
{
    public struct IsFrozen : IComponent { }
    public struct Velocity : IComponent { public float X, Y; }
    public struct Mass : IComponent { public float Value; }

    public struct Motion : IComponent
    {
        public float Speed;
        public float JumpForce;
    }
}
```
- By focusing Unity, the code generator should run and create a _Generated_ folder with generated versions of your [components][wiki/component].
  - If no `GeneratorSettings` asset previously existed, the generator will create a default one named _Settings_ in the same folder where you installed **Entia.Unity**.
  - Using the `GeneratorSettings` asset, you can customize the behavior of the generator.
- Define a couple [systems][wiki/system]
```csharp
using Entia.Injectables;
using Entia.Queryables;
using Entia.Systems;
using UnityEngine;

namespace Systems
{
    public struct UpdateVelocity : IRun
    {
        [None(typeof(Components.IsFrozen))]
        public readonly struct Query : IQueryable
        {
            public readonly Write<Components.Velocity> Velocity;
            public readonly Read<Components.Motion> Motion;
            public readonly Read<Components.Mass> Mass;
            public readonly Read<Components.Input> Input;
        }

        public readonly Resource<Entia.Resources.Time>.Read Time;
        public readonly Group<Query> Group;

        public void Run()
        {
            ref readonly var time = ref Time.Value;
            foreach (ref readonly var item in Group)
            {
                ref var velocity = ref item.Velocity();
                ref readonly var motion = ref item.Motion();
                ref readonly var mass = ref item.Mass();
                ref readonly var input = ref item.Input();

                velocity.X += (input.Direction * motion.Speed * time.Delta) / mass.Value;
                if (input.Jump) velocity.Y += motion.JumpForce / mass.Value;
            }
        }
    }

    public struct UpdatePosition : IRun
    {
        public readonly Group<Unity<Transform>, Read<Components.Velocity>> Group;

        public void Run()
        {
            foreach (ref readonly var item in Group)
            {
                var transform = item.Transform();
                ref readonly var velocity = ref item.Velocity();
                transform.position += new Vector3(velocity.X, velocity.Y);
            }
        }
    }
}
```
- Define a custom `ControllerReference` that will run your [systems][wiki/system].
```csharp
using Entia.Core;
using Entia.Nodes;
using Entia.Unity;
using static Entia.Nodes.Node;

namespace Controllers
{
    public class Main : ControllerReference
    {
        public override Node Node =>
            Sequence("TestController",
                Nodes.Default,
                System<Systems.UpdatePosition>(),
                System<Systems.UpdateVelocity>()
            );
    }
}
```
- In a scene, create an empty `GameObject` and add your newly defined controller to it.
  - This will automatically add a `WorldReference` on the `GameObject`.

![][tutorial/step1]

___

# References
Most of the integration with the Unity game engine is done through what are called _references_. These are convenient _MonoBehaviour_ wrappers that act as constructors and visualizers for **[Entia][entia]** elements. After initialization, references are only debug views for what is going on the **[Entia][entia]** side and are not strictly required. Other than [ControllerReference][wiki/controller] (which is where you define your execution graph), you will never have to define references yourself since the [code generator](#generator) will do all the boilerplate work.

# Generator
A lightweight code generator comes packaged with **Entia.Unity** to make the integration with the Unity game engine more seamless. It generates corresponding [references](#References) for every [component][wiki/component] and [resource][wiki/resource] that you define such that they can be inspected and adjusted in the editor just like regular _MonoBehaviour_ components. Additionally, it will generate convenient extensions for your [systems][wiki/system] to simplify their usage.

Most of the time you will not have to worry about the generator, but it is useful to know that it is triggered when a relevant C# script is imported by the Unity editor. It can also be manually triggered using the menu _Entia/Generator/Generate_.

The generator uses [Roslyn][roslyn] to run before the Unity compiler does such that it does not depend on the compiled assembly. This prevents many typical and unpleasant generator bugs (example: _you delete a type and the Unity compiler can't run because some generated code depends on it and since the generator depends on a successful compilation, it can't run either, forcing you to manually modify generated code_).

- The generator is smart enough to detect most renaming scenarios and renames the _.meta_ files associated with the generated _MonoBehaviour_ wrappers such that your links will not be lost.
  - Renaming a type through refactor is always detected.
  - Renaming a file is detected.
  - Renaming or changing the `namespace` of a type is detected as long as the file is not renamed at the same time.
- The generator exists only in the Unity editor and will never encumber your builds._