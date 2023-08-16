# Scalable ECS

# Common Components

## Mesh Filter
## Mesh Renderer
## Light Component
Several light types are supported by ``SIByL``:
- Singular Light
  - ``Directional Light``: an infinitely far light shooting its light rays all in the same direction.
    - **intensity**: the intensity of the directional light.
  - ``Point Light``: a light with a given position somewhere in a world that illuminates in all directions.
    - **intensity**: the constant amount of power per unit solid angle.
  - ``Spot Light``: a specialized point light that only shoots light rays in a specific cone.
    - **intensity**: the constant amount of power per unit solid angle.
    - **cosine total width**: cosine of the field angle, 0 means hemispherical coverage, 1 means no coverage.
    - **cosine falloff start**: cosine of the falloff start angle, blur the boundary when it is larger than cosine total width.
  - ``Virtual Point Light``: a specialized point light represents a light path for reuse.
    - // TODO
- Area Light
  - ``Triangle Light``
  - ``Rectangle Light``
  - ``Mesh Primitive Light``: making all primitives in the mesh filter component be light sources.
    - A special light type, making all primitives in the mesh filter component light sources.
      It will create more than one light in the global light list if the mesh filter components
      have more than one primitive. It is a practical way to unify the light sampling process as well as
      adopt any many-light algorithm.
  - ``Environment Light``