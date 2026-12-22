# 第三方来源、版权与许可

## vnavmesh unstuck CN

本仓库维护中文增强版本，沿用 vnavmesh 内部名和本仓库现有图标。感谢 veyn、xan_0、LeftEarbud 及所有贡献者。中文界面、主动脱困、双 IPC 兼容和相关改动由本分支维护。上游作者未为本分支提供背书。

- 原始导航插件 [vnavmesh / awgil/ffxiv_navmesh](https://github.com/awgil/ffxiv_navmesh)，原作者 veyn。本版沿用其网格构建、查询、移动、配置和界面代码。维护者已确认获得修改与公开分发本版二进制的授权。核查的上游版本 38d2a24 未附独立通用许可证，本说明不向第三方转授上游代码权利。
- 本版使用并改编了 [AtmoOmen/Navex](https://github.com/AtmoOmen/Navex) 的源码和地图数据，参考其 IPC、动作与计划语义，适配跳跃连接、运动参数、飞行与潜水、特殊地图转移。参考源码版本 7c37d2c，原项目名 **Navex**，作者 **AtmoOmen**。代码采用 [BSD-3-Clause](https://github.com/AtmoOmen/Navex/blob/main/LICENSE)，完整原文列于下方。该许可仅适用于相应代码，不涵盖项目名称、图标等标识，参见[命名政策](https://github.com/AtmoOmen/Navex/blob/main/TRADEMARK.md)。本版未使用 Navex 的图标或视觉标识。
- [FFXIVClientStructs.Expansion](https://git.atmoomen.top/AtmoOmen/FFXIVClientStructs.Expansion) 为 AtmoOmen 的独立依赖。随包 DLL 取自 Navex 1.0.1.0 发布包，用于起飞、潜水及移动控制。维护者已确认获准随本插件分发此 DLL，不将其归入 Navex 的 BSD 许可。
- 导航算法依赖 [DotRecast](https://github.com/xanunderscore/DotRecast) 修改版，源自 DotRecast 与 Recast/Detour，按 zlib 许可保留声明。所用版本含改动。
- 图形组件 [SharpDX 4.2.0](https://github.com/sharpdx/SharpDX/tree/v4.2.0) 和序列化组件 [Newtonsoft.Json 13.0.3](https://github.com/JamesNK/Newtonsoft.Json) 采用 MIT 许可。
- 感谢 Dalamud、FFXIVClientStructs、DailyRoutines 和 OmenTools 相关项目。本插件独立维护，与上述项目及游戏运营方无隶属关系。兼容名称只用于说明接口和来源。

## Navex · BSD-3-Clause

Copyright (c) 2026 AtmoOmen (Navex).

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.

3. neither the name of the copyright holder nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.


## DotRecast · zlib

Copyright (c) 2015 Mikko Mononen memon@inside.org, Piotr Piastucki, choi ikpil ikpil@naver.com


This software is provided 'as-is', without any express or implied
warranty.  In no event will the authors be held liable for any damages
arising from the use of this software.

Permission is granted to anyone to use this software for any purpose,
including commercial applications, and to alter it and redistribute it
freely, subject to the following restrictions:

1. The origin of this software must not be misrepresented; you must not
claim that you wrote the original software. If you use this software
in a product, an acknowledgment in the product documentation would be
appreciated but is not required.
2. Altered source versions must be plainly marked as such, and must not be
misrepresented as being the original software.
3. This notice may not be removed or altered from any source distribution.


## SharpDX · MIT

Copyright (c) 2010-2014 SharpDX - Alexandre Mutel

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.


## Newtonsoft.Json · MIT

The MIT License (MIT)

Copyright (c) 2007 James Newton-King

Permission is hereby granted, free of charge, to any person obtaining a copy of
this software and associated documentation files (the "Software"), to deal in
the Software without restriction, including without limitation the rights to
use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of
the Software, and to permit persons to whom the Software is furnished to do so,
subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS
FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER
IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.


