# 3d-mini-gta
3d mini gta

import math
import random

from direct.showbase.ShowBase import ShowBase
from direct.task import Task
from direct.gui.OnscreenText import OnscreenText
from panda3d.core import (
    ClockObject, Geom, GeomNode, GeomTriangles, GeomVertexData,
    GeomVertexFormat, GeomVertexWriter, NodePath, Point3, TextNode
)


def make_box(w, d, h, color):
    """Code se ek box banata hai (x = width, y = depth, z = height). Neeche z=0 par hota hai."""
    fmt = GeomVertexFormat.getV3c4()
    vdata = GeomVertexData("box", fmt, Geom.UHStatic)
    vw = GeomVertexWriter(vdata, "vertex")
    cw = GeomVertexWriter(vdata, "color")
    tris = GeomTriangles(Geom.UHStatic)

    hw, hd = w / 2, d / 2
    # (4 corners, brightness) — alag alag brightness se 3D jaisa dikhta hai
    faces = [
        ([(-hw, -hd, 0), (hw, -hd, 0), (hw, -hd, h), (-hw, -hd, h)], 0.75),
        ([(hw, hd, 0), (-hw, hd, 0), (-hw, hd, h), (hw, hd, h)], 0.75),
        ([(-hw, hd, 0), (-hw, -hd, 0), (-hw, -hd, h), (-hw, hd, h)], 0.55),
        ([(hw, -hd, 0), (hw, hd, 0), (hw, hd, h), (hw, -hd, h)], 0.55),
        ([(-hw, -hd, h), (hw, -hd, h), (hw, hd, h), (-hw, hd, h)], 1.0),
    ]
    for i, (pts, shade) in enumerate(faces):
        for p in pts:
            vw.addData3(*p)
            cw.addData4(color[0] * shade, color[1] * shade, color[2] * shade, 1)
        b = i * 4
        tris.addVertices(b, b + 1, b + 2)
        tris.addVertices(b, b + 2, b + 3)

    geom = Geom(vdata)
    geom.addPrimitive(tris)
    node = GeomNode("box")
    node.addGeom(geom)
    np = NodePath(node)
    np.setTwoSided(True)  # winding ki tension nahi
    return np


class MiniGTA(ShowBase):
    def __init__(self):
        ShowBase.__init__(self)
        self.disableMouse()  # camera hum khud control karenge
        self.setBackgroundColor(0.55, 0.8, 1, 1)
        random.seed(7)

        self.blocks = []  # buildings ki (x, y, half_w, half_d) list, collision ke liye
        self.build_city()
        self.build_car()

        # Keyboard
        self.keys = {}
        for k in ["w", "a", "s", "d", "arrow_up", "arrow_down", "arrow_left", "arrow_right"]:
            self.keys[k] = False
            self.accept(k, self.set_key, [k, True])
            self.accept(k + "-up", self.set_key, [k, False])

        self.speed = 0.0
        self.hud = OnscreenText(
            text="", pos=(-1.3, 0.9), scale=0.06,
            fg=(1, 1, 1, 1), align=TextNode.ALeft
        )
        self.taskMgr.add(self.update, "update")

    # ---------- City ----------
    def build_city(self):
        # Zameen
        make_box(500, 500, 0.2, (0.35, 0.6, 0.35)).reparentTo(self.render)\
            .setPos(0, 0, -0.2)

        road_color = (0.2, 0.2, 0.22)
        white = (1, 1, 1)

        # Sadak ki lines (roads har 30 unit par)
        for i in range(-6, 7):
            make_box(8, 400, 0.05, road_color).reparentTo(self.render).setPos(i * 30, 0, 0)
            make_box(400, 8, 0.05, road_color).reparentTo(self.render).setPos(0, i * 30, 0)

        # Center line (dashed), intersection par skip karte hain
        for i in range(-6, 7):
            for j in range(-180, 180, 10):
                m = j % 30
                if min(m, 30 - m) < 6:
                    continue
                make_box(0.4, 4, 0.06, white).reparentTo(self.render).setPos(i * 30, j, 0.05)
                make_box(4, 0.4, 0.06, white).reparentTo(self.render).setPos(j, i * 30, 0.05)

        # Buildings: har block mein ek building
        colors = [(0.7, 0.7, 0.75), (0.8, 0.7, 0.55), (0.6, 0.35, 0.3),
                  (0.5, 0.55, 0.7), (0.85, 0.85, 0.8)]
        for ix in range(-6, 6):
            for iy in range(-6, 6):
                cx = ix * 30 + 15
                cy = iy * 30 + 15
                if abs(cx) < 14 and abs(cy) < 14:  # spawn area khali
                    continue
                w = random.uniform(8, 14)
                d = random.uniform(8, 14)
                h = random.uniform(5, 35)
                bx = cx + random.uniform(-2, 2)
                by = cy + random.uniform(-2, 2)
                col = random.choice(colors)
                make_box(w, d, h, col).reparentTo(self.render).setPos(bx, by, 0)
                self.blocks.append((bx, by, w / 2, d / 2))

    # ---------- Car ----------
    def build_car(self):
        self.car = NodePath("car")
        self.car.reparentTo(self.render)
        make_box(2.0, 4.0, 1.0, (0.9, 0.1, 0.1)).reparentTo(self.car)          # body
        make_box(1.8, 2.2, 0.8, (0.2, 0.25, 0.35)).reparentTo(self.car).setPos(0, -0.2, 1.0)  # cabin
        for x in (-1.05, 1.05):          # pahiye
            for y in (-1.4, 1.4):
                make_box(0.3, 0.8, 0.6, (0.05, 0.05, 0.05)).reparentTo(self.car).setPos(x, y, 0)

    # ---------- Controls & Update ----------
    def set_key(self, key, value):
        self.keys[key] = value

    def collides(self, x, y):
        for bx, by, hw, hd in self.blocks:
            if abs(x - bx) < hw + 1.2 and abs(y - by) < hd + 2.2:
                return True
        return False

    def update(self, task):
        dt = min(ClockObject.getGlobalClock().getDt(), 0.05)
        k = self.keys

        # Speed (accelerate / brake / friction)
        accel, brake, friction = 18.0, 30.0, 8.0
        max_fwd, max_rev = 35.0, -12.0
        if k["w"] or k["arrow_up"]:
            self.speed += accel * dt
        elif k["s"] or k["arrow_down"]:
            if self.speed > 0:
                self.speed -= brake * dt
            else:
                self.speed -= accel * 0.6 * dt
        else:
            if self.speed > 0:
                self.speed = max(0, self.speed - friction * dt)
            elif self.speed < 0:
                self.speed = min(0, self.speed + friction * dt)
        self.speed = max(min(self.speed, max_fwd), max_rev)

        # Steering (sirf tab jab car chal rahi ho)
        turn = 0
        if k["a"] or k["arrow_left"]:
            turn = 1
        if k["d"] or k["arrow_right"]:
            turn = -1
        if abs(self.speed) > 0.5:
            direction = 1 if self.speed > 0 else -1
            factor = min(abs(self.speed) / 15, 1)
            self.car.setH(self.car.getH() + turn * 70 * dt * direction * factor)

        # Movement: car ki aage wali direction mein
        old = self.car.getPos()
        rad = math.radians(self.car.getH())
        new_x = old.x - math.sin(rad) * self.speed * dt
        new_y = old.y + math.cos(rad) * self.speed * dt

        if self.collides(new_x, new_y):
            self.speed = 0
        else:
            self.car.setPos(new_x, new_y, 0)

        # Camera car ke peeche smoothly follow kare
        pos = self.car.getPos()
        rad = math.radians(self.car.getH())
        desired = Point3(pos.x + math.sin(rad) * 14, pos.y - math.cos(rad) * 14, pos.z + 6)
        cam = self.camera.getPos()
        t = min(1, dt * 5)
        self.camera.setPos(cam + (desired - cam) * t)
        self.camera.lookAt(pos.x, pos.y, pos.z + 1.5)

        self.hud.setText(f"Speed: {int(abs(self.speed) * 3.6)} km/h")
        return Task.cont


if __name__ == "__main__":
    game = MiniGTA()
    game.run()
