# Three.js | React three Fiber

Created by: Talal Emara
Category: VR expirment Builder
Last updated time: September 11, 2025 1:59 AM

# Fundamentals

Hello world Code

```jsx
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Hello, Three.js!</title>
  <style>
    body { margin: 0; }
    canvas { width: 100%; height: 100%; }
  </style>
</head>
<body>
  <script src="http://cdnjs.cloudflare.com/ajax/libs/three.js/r70/three.min.js"></script>
  <script>
    (function() {

      var scene = new THREE.Scene();
      var camera = new THREE.PerspectiveCamera(
        100,                                      // Field of View
        window.innerWidth / window.innerHeight,  // aspect ratio
        0.1,                                     // near clipping plane
        1000                                     // far clipping plane
      );
      var renderer = new THREE.WebGLRenderer({
        alpha: true,     // transparent background
        antialias: true  // smooth edges
      });

      renderer.setSize(window.innerWidth, window.innerHeight);
      document.body.appendChild(renderer.domElement);

      var geometry = new THREE.BoxGeometry(1, 1, 1);
      var material = new THREE.MeshNormalMaterial();
      var cube = new THREE.Mesh(geometry, material);
      scene.add(cube);

      camera.position.z = 5; // move camera back so we can see the cube

      var render = function() {
        requestAnimationFrame(render);
        renderer.render(scene, camera);

        // rotate cube a little each frame
        cube.rotation.x += 0.005;
        cube.rotation.y += 0.005;
      };

      render();

    })();
  </script>
</body>
</html>
```

there are 3 main **core components to display anything**

- Scene
- Camera
- Renderer

```jsx
 var scene = new THREE.Scene();
 var camera = new THREE.PerspectiveCamera(
        100,                                      // Field of View
        window.innerWidth / window.innerHeight,  // aspect ratio
        0.1,                                     // near clipping plane
        1000                                     // far clipping plane
      );
 var renderer = new THREE.WebGLRenderer({
        alpha: true,     // transparent background
        antialias: true  // smooth edges
      });
```

### Scene

The scene is the world where the objects are placed. It contain cameras, lights and any object.

### Camera

the view of the user. it takes number of arguments that affect how the user see it

1. **Field of view (FOV)** in deg. it is the extent of the scene that is seen on the display at any given moment
2. **Aspect ratio (width/height)** usually takes the inner dimensions of the window to preserve the result on any display. so window.innerWidth / window.innerHeight
3. **Near / Far arguments** the limits of the shown world in z axis.
4. **Position** 

### Renderer

The projector that draws the frame.  we use WebGLRenderer. this also take some values like **setSize** that determine the resolution of rendering and so on

We need **Canvas tag** for Html as this is the corresponding to Renderer

---

## Objects

any 3d object consists of 2 things

- Geometry that determine the shape of the object
- Material that determine the colour and how it handles the light

and the object itself is called Mesh that takes Geometry and Material

we add this mesh to the Scene (World)

```jsx
const geometry = new THREE.BoxGeometry( 1, 1, 1 );
const material = new THREE.MeshBasicMaterial( { color: 0x00ff00 } );
const cube = new THREE.Mesh( geometry, material );
scene.add( cube );
```

---

## Rendering

This will create a loop that causes the renderer to draw the scene every time the screen is refreshed (on a typical screen this means 60 times per second)

```html
var render = function() {
        requestAnimationFrame(render);
        renderer.render(scene, camera);

        // rotate cube a little each frame
        cube.rotation.x += 0.005;
        cube.rotation.y += 0.005;
      };

      render();
```

`requestAnimationFrame` which is internally used in `WebGLRenderer` most important one is that it pauses when the user navigates to another browser tab, hence not wasting their precious processing power and battery life.