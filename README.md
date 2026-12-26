# The Quaternion Sandwich

Where does a vector go between the two multiplications in a quaternion rotation?

This interactive demonstration lets you watch the first product move inside a unit ball while the completed rotation stays on the surface. The gold arrow gets shorter, thicker, and brighter as more of the quaternion's unit length lies along the scalar axis.

**Use the interactive demo.** Use the Github pages [live demo](https://pubinv.github.io/Quaternion-Visualization/).

**Run it locally.** Download or clone this repository and open [index.html](index.html) in a browser. The file contains the entire program and works offline. No build tools, server, or external libraries are required.

## Try these three experiments

Use **Sweep θ** to animate the rotation, or move the slider by hand. Drag the sphere to change your viewpoint. The blue arrow is the input, the gold arrow shows the spatial part of the first product, and the coral arrow shows the result.

1. **Make a unit quaternion disappear from view.** Choose **Parallel** and set θ to 180°. The gold arrow shrinks to a bright dot. The first product is −1, so its entire length lies in the scalar dimension. The second multiplication restores the original vector.
2. **Keep the arrow on the sphere.** Choose **Perpendicular** and sweep θ. The gold arrow turns through half the angle of the coral arrow. Its scalar component stays zero.
3. **Watch the signs change.** Choose **45°** and compare θ = 0° with θ = 360°. The coral arrow returns to the starting point, while the gold arrow ends opposite the blue one.

## How to read the geometry

The green target marks the rotation axis $k$. The inclination $\beta$ is the angle from $k$ to the input vector $v$. The animation uses

$$
v=i\sin\beta+k\cos\beta,\qquad
x=\cos(\theta/2)+k\sin(\theta/2),\qquad
v'=xvx^{-1}.
$$

For the first product $xv$, the signed scalar component $w$ and the spatial length $r$ satisfy

$$
w=-\cos\beta\sin(\theta/2),\qquad r^2+w^2=1.
$$

The gold digits give the sign of $w$. The arrow's brightness and thickness encode its magnitude. Camera perspective can also make an arrow look short, so use the displayed value of $r$ to check its length in 3D.

### The arcs and the orbit answer different questions

The **coral orbit** shows all possible final positions as θ varies. The **two solid arcs** show how to reach the current result by applying each multiplication gradually, one after the other. For fixed θ, their four-dimensional paths are $x^t v$ and $xv x^{-t}$ for $0\le t\le1$, using $x^t=\cos(t\theta/2)+k\sin(t\theta/2)$.

Try θ = 120° and β = 45°. Toggle the overlays one at a time.

| Overlay | What to look for |
| --- | --- |
| Full ellipses | Each arc lies on the spatial projection of a great circle in four dimensions. Both ellipses have semiaxes 1 and $\sin\beta$. |
| Great circles | Radially extend the points of each ellipse to the sphere. Both circles pass through the gold diamond when the intermediate direction is defined and the ellipses are nondegenerate. |
| Foci | The gold pair lies at $\pm(k\cdot v)v$. The coral pair lies at $\pm(k\cdot v')v'$. |
| Perpendiculars | Each dotted segment connects a pole to its projection onto a major axis. A right angle in space may look oblique on screen. |

At β = 90°, both ellipses become circles. At β = 0° or 180°, they collapse to a line segment.

## Publish with GitHub Pages

1. Put `index.html`, `README.md`, `LICENSE`, and `.nojekyll` at the repository root on the `main` branch.
2. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/ (root)**, then save. After deployment, open the site URL shown by GitHub.
4. Add that URL to the repository's **About** section so readers can launch the animation from the repository page.

See [GitHub's publishing instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Credits and license

Robert L. Read proposed using spatial foreshortening to visualize the scalar component and guided the interactive design. ChatGPT (OpenAI) assisted with the mathematics, implementation, and documentation.

The complementary-plane explanation draws on Ron Goldman's [“Understanding quaternions”](https://doi.org/10.1016/j.gmod.2010.10.004), *Graphical Models* 73 (2011), 21–49.

Copyright © 2026 Robert L. Read. Distributed under the [GNU Affero General Public License, version 3 or later](LICENSE). SPDX identifier `AGPL-3.0-or-later`.
