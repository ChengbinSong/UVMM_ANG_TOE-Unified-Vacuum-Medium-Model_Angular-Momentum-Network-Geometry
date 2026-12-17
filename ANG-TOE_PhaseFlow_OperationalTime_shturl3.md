# 相位流与操作物理时间
## ——基于六相位闭环—克利福德—傅里叶合成模型

**版本**：Article-PT-v1.3（审查修订版）  
**定位**：假说性理论框架；非现有实验验证的标准物理理论。  
**更新说明**：修正度量号差与克利福德代数约定；统一赝标量 \(I\) 与复表示；将 \(\rho_\phi\) 明确定位为标量相位投影；附录给出完整频域形式、推导、归一化与数值验算协议。
**作者**：宋承斌
repository: "[https://github.com/ChengbinSong/UVMM_ANG_TOE-Unified-Vacuum-Medium-Model_Angular-Momentum-Network-Geometry)"
doi: "https://doi.org/10.5281/zenodo.24686092"
---

## 摘要

时间存在两层不同含义：

1. **相位流参数 \(\tau\)**：量子态整体相位演化的数学标记，不可由仪器直接读出；
2. **操作物理时间 \(t_{\rm clock}\)**：由局域驻相量子闭环构成的物理振荡器（如原子钟）通过周期计数读出的时间刻度。

二者由单调标定映射
\[
t_{\rm clock}=f(\tau),\qquad f'(\tau)>0
\]
联系。线性标定仅在弱引力、低拓扑涨落的局域惯性区域近似成立；引力红移、钟慢效应、宇宙学红移，不改变底层相位流，而体现为不同局域子系统标定斜率 \(f'(\tau)\) 的差异。

底层自由度是六组带方向的角动量相位，嵌入六维克利福德代数。通过克利福德多矢量指数映射与标量投影，六维带方向相位收缩为标量相位投影 \(\rho_\phi\)。局域驻相闭环的周期计数给出可操作物理时间。量子力学演化时间与相对论固有时，是同一底层六相位几何干涉结构在不同局域标定下的操作表象。

**关键词**：涌现时间；相位流；操作时间；时钟标定；克利福德代数；标量相位投影；量子演化；固有时；被动相位阵列

---

## 1 引言

在经典与量子理论中，时间通常直接作为基础几何坐标或哈密顿演化参数。但涌现时间研究提示：

\[
\text{理论公式中的演化参数}\neq\text{实验室钟表读出的物理时间}.
\]

在六相位闭环—克利福德—傅里叶合成模型中，本体自由度为六组角动量相位，时间不是基础本体自由度。模型引入全局相位流参数 \(\tau\) 驱动量子态相位演化；但 \(\tau\) 本身不能被仪器直接测量。

可观测物理时间必须由系统内部局域物理子系统（驻相闭环构成的原子振荡器）操作定义。本文梳理双层时间逻辑、数学形式、时间起源、量子与相对论统一、时钟误差预算，以及主观时间的类比图像。

**核心区分**：

1. 相位流参数 \(\tau\)：数学演化标记，不可直接读出；
2. 操作物理时间 \(t_{\rm clock}\)：原子钟周期计数，实验可观测刻度。

---

## 2 相位流：数学层面的演化参数

量子态在相位流上的克利福德—傅里叶演化形式：

\[
\Psi_\tau(\boldsymbol\phi,\boldsymbol\chi)
=
\int\frac{d^3k}{(2\pi)^{3/2}}
\sum_{m\in\mathbb Z^3}
e^{I\mathbf k\cdot\boldsymbol\phi+Im\cdot\boldsymbol\chi}
U(\boldsymbol\chi)\,
e^{-IE_{\mathbf k,m}\tau/\hbar}
P_+\hat\Psi(\mathbf k,m).
\]

其中 \(I\) 为赝标量单位；在选定复结构子空间可等价写为 \(i\)。谱能量定义为

\[
E_n=\hbar\frac{d\theta_n}{d\tau}.
\]

**\(\tau\) 的核心性质**：

1. \(\tau\) 是量子态整体相位推进的标记参数，属于理论数学脚手架，不是模型的物理本体自由度；
2. 无实验装置可直接测量 \(\tau\) 的数值，不存在 \(\tau\) 的仪器读数；
3. \(\tau\) 自身没有量子涨落；全部量子涨落来自量子态 \(\Psi_\tau\) 内部相位与角动量的弥散；
4. 即使所有物理时钟崩坏，\(\tau\) 仍可作数学演化；数学流存在不等于存在可感知物理时序；
5. \(\tau\) 不自带“秒”等物理单位；物理单位只能通过物理振荡器标定引入。

**误区警示**：不要把 \(\tau\) 理解为牛顿绝对时间；它只是量子态相位的流标记，不是宇宙的物理背景时间。

---

## 3 时间起源：克利福德多矢量标量投影

底层本体自由度为六组带方向的角动量相位，嵌入六维克利福德代数
\[
\mathcal{Cl}(0,6)
\]
（本文以基矢满足 \(e_i e_j+e_j e_i=2\delta_{ij}\) 为准，即六维相位空间取欧氏号差 \((+,+,+,+,+,+)\)；不同文献记法可能不同，本文以代数关系为准）。

正交基：
\[
\{e_1,e_2,e_3,e_4,e_5,e_6\}.
\]

六相位构成 1-矢量：
\[
\boldsymbol\phi(\tau)=\sum_{i=1}^6\phi_i(\tau)e_i.
\]

构造克利福德指数：
\[
\exp\big(\boldsymbol\phi(\tau)\big)
=\cos|\boldsymbol\phi|
+\hat{\boldsymbol\phi}\sin|\boldsymbol\phi|,
\qquad
\hat{\boldsymbol\phi}=\frac{\boldsymbol\phi}{|\boldsymbol\phi|}.
\]
该指数展开包含标量、1-矢量、双矢量直至 6-体积元各阶多矢量分量，保留六相位之间的几何耦合关系。

**定义标量相位投影**：
\[
\boxed{
\rho_\phi(\tau)
=
\left\langle
\exp\big(\boldsymbol\phi(\tau)\big)
\right\rangle_0
=
\cos|\boldsymbol\phi(\tau)|.
}
\]
其中 \(\langle\cdots\rangle_0\) 为克利福德代数标量投影算子。

性质：
\[
\rho_\phi\in[-1,1].
\]
正负代表相位干涉同向或反向；若需正定相位密度，取
\[
\rho_\phi^2.
\]

标量相位投影相对相位流的变化率：
\[
\dot\rho_\phi
=\frac{d\rho_\phi(\tau)}{d\tau}.
\]

局域驻相闭环钟子系统（原子钟、神经振荡被动采样阵列）建立单调标定映射：
\[
t_{\rm clock}=f(\tau),\qquad f'(\tau)>0,
\]
把相位投影变化速率换算为仪器可读或主观感知的时间流速：
\[
\frac{dt_{\rm clock}}{d\tau}=f'(\tau).
\]
于是
\[
\boxed{
\frac{d\rho_\phi}{dt_{\rm clock}}
=
\frac{\dot\rho_\phi}{f'(\tau)}.
}
\]

**物理陈述**：不存在独立的时间本体。时间起源于六维带方向角动量相位的几何干涉，经克利福德多矢量标量投影得到标量相位投影；标量相位投影随相位流的变化率，由局域振荡闭环标定，生成可操作物理时间。人脑被动全局采样相位信号，以神经振荡为内部相干基准，实现同一套收缩机制，产生主观时间流逝感。

**建模工具备注**：

1. \(\mathcal{Cl}(0,6)\)：承载六相位多矢量耦合；
2. 克利福德指数映射：实现多矢量相位干涉；
3. 标量投影 \(\langle\cdots\rangle_0\)：高维矢量相位到标量相位投影的收缩算子；
4. 流参数微分：定义相位投影变化速率；
5. 单调标定映射 \(f(\tau)\)：区分数学相位流与操作物理时间；
6. 完整频域形式见附录：
\[
t=\Omega_0^{-1}\left\langle
\tilde u\lrcorner\,\mathcal S[C]
\right\rangle_0.
\]

---

## 4 统一表述：量子演化时间与相对论固有时

底层不变结构：全局相位流参数 \(\tau\)。它是模型数学演化标记，不具备局域时钟读数，不随洛伦兹变换伸缩。

### 4.1 量子力学一侧

量子态演化由相位流驱动：
\[
\frac{d\Psi}{d\tau}
=-\frac{i}{\hbar}\hat H\Psi.
\]
这里演化参数是 \(\tau\)。常规量子力学写的薛定谔时间 \(t_Q\)，是局域稳定时钟给出的标定：
\[
t_Q=f_Q(\tau).
\]
弱引力、惯性近似下为线性标定：
\[
t_Q=k_Q\tau.
\]
标准量子力学时间是局域时钟读出的操作时间，不是底层相位流本身。量子不确定关系、寿命—线宽关系、量子速度极限，均在标定后时间上写出；它们在相位流 \(\tau\) 上的形式保持自洽，标定变换只重新刻度，不破坏约束结构。

### 4.2 相对论一侧

相对论固有时 \(\tau_{\rm proper}\) 是局域时钟沿自身世界线的标定读出：
\[
\tau_{\rm proper}=f_{\rm prop}(\tau).
\]
不同观者、不同引力势、不同速度，对应不同标定函数 \(f_{\rm prop}\)，斜率 \(f'_{\rm prop}(\tau)\) 区分钟慢、引力红移。度规描述不同局域标定映射之间的变换关系，不修改底层相位流上的相位演化 \(\boldsymbol\phi(\tau)\)。

### 4.3 统一核心式子

对任意局域稳定驻相闭环时钟：
\[
t_{\rm local}=f(\tau),\qquad
\frac{dt_{\rm local}}{d\tau}=f'(\tau),
\]
\[
\boxed{
\frac{d\rho_\phi}{dt_{\rm local}}
=
\frac{\dot\rho_\phi}{f'(\tau)}.
}
\]

- 量子力学：取近似不变 \(f'\)，把 \(t_{\rm local}\) 当均匀时间参数；
- 广义相对论：允许 \(f'\) 随世界线位置、引力势变化，固有时沿世界线积分；
- 底层不变量：\(\boldsymbol\phi(\tau),\ \rho_\phi(\tau),\ \dot\rho_\phi\)。

**物理结论**：量子力学时间与相对论固有时，不是两种时间本体，而是同一底层相位流结构在不同局域时钟标定下的操作表象。

---

## 5 操作物理时间：局域闭环振荡器的读出

物理时间依赖局域驻相闭环钟子系统。原子内部能级振荡对应满足驻相、角动量局域化条件的一组相位闭环。

钟子系统可观测量：
\[
\hat{\mathcal O}_{\rm clock}(\tau)
=
\sum_n\mathcal O_n e^{-iE_n\tau/\hbar}.
\]
两点自关联函数：
\[
G_{\rm clock}(\tau,\tau')
=
\langle\Psi|
\hat{\mathcal O}_{\rm clock}^\dagger(\tau)
\hat{\mathcal O}_{\rm clock}(\tau')
|\Psi\rangle.
\]

一个物理振荡器能够充当时钟，必须满足：

1. 驻相局域化条件 \(\sigma_L\ll|\bar L|\)，闭环很少融合、断裂；
2. 环境耦合弱，退相干可控；
3. 关联函数可化简为仅依赖流参数差：
\[
G_{\rm clock}(\tau,\tau')=G_{\rm clock}(\tau-\tau');
\]
4. 振荡模式稳定，周期可重复。

\(t_{\rm clock}\) 即操作意义的物理时间，即原子钟输出时间刻度。不存在脱离物理振荡闭环的裸物理时间。

---

## 6 不确定关系与时钟总误差预算

钟子系统相位、共轭角动量服从本体相位—角动量不确定关系：
\[
\sigma_{\phi_{\rm clock}}\,\sigma_{L_{\rm clock}}
\gtrsim\frac{\hbar}{2}.
\]
由此导出时钟本体量子时间不确定下限：
\[
\boxed{
\sigma_{t,\rm quant}
\gtrsim
\frac{\hbar}{2\sigma_{L_{\rm clock}}}
\left|
\frac{\partial t_{\rm clock}}{\partial\phi_{\rm clock}}
\right|.
}
\]

时钟总误差含四项近似统计独立来源：

1. \(\sigma_{t,\rm quant}\)：本体相位—角动量不确定，硬理论下限；提高时钟精度必然增大对周围环境角动量扰动，不存在无限精确又无扰动的时钟；
2. \(\sigma_{t,\rm fourier}\)：有限观测窗口带来的傅里叶频谱分辨极限；
3. \(\sigma_{t,\rm drift}\)：标定斜率漂移；来源包括引力势、相对运动、局域拓扑涨落：
\[
\sigma_{t,\rm drift}
\sim
\left|\frac{\Delta f'}{f'}\right|T_{\rm obs};
\]
4. \(\sigma_{t,\rm deco}\)：环境耦合带来退相干附加噪声，可屏蔽但无法完全消除。

总误差平方合成：
\[
\boxed{
\sigma_{t,\rm total}^2
\gtrsim
\sigma_{t,\rm quant}^2
+\sigma_{t,\rm fourier}^2
+\sigma_{t,\rm drift}^2
+\sigma_{t,\rm deco}^2.
}
\]

**失效判据**：闭环大量融合断裂、驻相条件破坏时，上式不再成立；物理时间概念失效，但相位流 \(\tau\) 仍保有数学定义。

---

## 7 能量—演化时间关系与标定变换不变性

本模型中物理时间不是厄米算符，因此不把
\(\sigma_E\sigma_t\ge\hbar/2\)
当作基础公理。使用量子速度极限、傅里叶分辨、寿命—线宽等操作形式。

流表象下量子速度极限：
\[
\tau_\perp\ge\frac{\pi\hbar}{2\Delta E_\tau}.
\]
在线性标定 \(t_{\rm clock}=k\tau\)：
\[
\Delta E_t=\frac{\Delta E_\tau}{k},
\qquad
\Delta t_{\rm evol}=k\Delta\tau_{\rm evol}.
\]
乘积保持不变：
\[
\Delta E_t\Delta t_{\rm evol}
=
\Delta E_\tau\Delta\tau_{\rm evol}.
\]

不稳定粒子流表象：
\[
\Psi_\tau\propto
e^{-iE_0\tau/\hbar}
e^{-\Gamma_\tau\tau/(2\hbar)}.
\]
线性标定后：
\[
\Gamma_t=\frac{\Gamma_\tau}{k},
\qquad
\tau_{\rm life,phys}=\frac{k\hbar}{\Gamma_\tau},
\]
寿命—宽度乘积对标定不变：
\[
\Gamma_t\tau_{\rm life,phys}\sim\hbar.
\]
标定映射只把数学相位流关系翻译为实验室可观测关系，不改变底层物理约束。非线性情形下，仅在很小的局部邻域维持上述乘积关系。

---

## 8 宇宙学应用：全局相位流与局域时钟分化

相位流参数 \(\tau\) 是全希尔伯特空间的全局数学参数。宇宙没有普适全局标定系数 \(k_{\rm global}\)。宇宙中每一处局域钟子系统拥有自己的映射：
\[
t_{\rm clock,i}=f_i(\tau).
\]
大尺度均匀各向同性近似下，对大量远离引力束缚的局域钟做统计平均：
\[
\bar t_{\rm cosmo}
=
\langle t_{\rm clock,i}\rangle_{\text{宇宙大尺度平均}}.
\]
\(\bar t_{\rm cosmo}\) 只是统计拟合量，不是宇宙本体自带时间；早期宇宙闭环大量产生湮灭，很多子系统不再满足时钟条件，该拟合失效。

### 宇宙红移推导

发射端光源标定 \(t_e=f_e(\tau)\)，接收观测者标定 \(t_o=f_o(\tau)\)；同一光子对应相位流间隔 \(\Delta\tau\)。

发射物理周期：
\[
\Delta t_e=f_e'\Delta\tau.
\]
接收物理周期：
\[
\Delta t_o=f_o'\Delta\tau.
\]
红移定义：
\[
1+z=\frac{\Delta t_o}{\Delta t_e}
=\frac{f_o'}{f_e'}.
\]
标准 FRW 宇宙中，标定斜率正比尺度因子 \(f'\propto a(\tau)\)，恢复标准红移：
\[
1+z=\frac{a_o}{a_e}.
\]
若叠加局部拓扑涨落带来标定斜率相对扰动
\(\epsilon_{\rm top}=\Delta f'/f'\)，一阶修正：
\[
\frac{\delta z}{1+z}
\simeq
\epsilon_{{\rm top},o}
-\epsilon_{{\rm top},e}.
\]

**物理图像**：底层相位流间隔不变；红移来源于发射端与接收端两套局域时钟标定斜率的比值差异。

---

## 9 讨论：主观时间、被动相位阵列与其他方案

### 9.1 主观时间

人的主观时间生成机制更接近**被动雷达/被动声呐阵列**：不主动向外发射探测波，仅对传入的全局相位信号做多通道采样；以内部神经集群振荡作为相干基准，比对各路信号的相位相对变化，叠加、低通收缩为标量相位投影，形成时序感知。事件先后与变化速率由全局相位相对变化统计得到，不依赖单一外部时钟。主观时间的非线性、注意力加权、情绪调制，等价于被动阵列的自适应增益与相干积分策略。

### 9.2 矢量相位收缩为标量的数学路线

- 圆形统计：工程相位平均；
- 相位约化：耦合振荡集群；
- 克利福德多矢量投影：底层几何本体。

本文底层选用克利福德代数方案，因为它天然承载相位方向、双矢量扭转信息，再由标量投影完成收缩。

### 9.3 与其他涌现时间方案比较

**Page–Wootters 机制**：无外部演化参数，施加全局约束 \(H|\Psi\rangle=0\)，时间来自子系统纠缠。本体更简约，但处理粒子衰变、散射等低能计算复杂。

**本文方案**：保留相位流 \(\tau\) 作为数学脚手架，不施加全局零哈密顿约束；物理可观测时间仍来自局域子系统关联与振荡器读出。取舍是牺牲本体的完全无外部参数，换取低能粒子物理可计算性，适合面向实验预言的低能有效模型。

**关键告诫**：

- \(\tau\neq\) 物理时间；
- 物理时间是操作导出量，依赖真实物理振荡器；
- 时序失效不等于理论演化描述消失。

---

## 10 结论

1. 相位流参数 \(\tau\) 是量子态相位演化的纯数学标记，不可直接测量；即使全部时钟崩坏，仍保持数学自洽。
2. 可观测物理时间 \(t_{\rm clock}\) 起源于六维带方向角动量相位的几何干涉，经克利福德多矢量标量投影给出标量相位投影 \(\rho_\phi\)；再由局域驻相闭环振荡器通过周期计数操作读出，由单调标定映射 \(t_{\rm clock}=f(\tau)\) 与相位流联系。正定相位密度可取 \(\rho_\phi^2\)。
3. 该框架统一量子演化时间与相对论固有时：二者是同一底层相位结构在不同局域标定下的操作表象；量子侧侧重态演化，相对论侧侧重观者之间标定斜率变换。
4. 时钟受相位—角动量不确定关系约束，存在不可消除的本体量子精度下限；时钟精度越高，对环境扰动越强。人脑被动全局采样相位信号，以同类收缩机制产生主观时间流逝感。
5. 钟慢效应、引力红移、宇宙学红移，不是相位流本身改变，而是不同局域子系统标定映射斜率发生差异。
6. 量子速度极限、寿命—线宽等物理约束在标定变换下保持不变。强耦合、闭环大量湮灭时物理时间失效，相位流依旧存在。

---

## 参考文献提示

[1] Page, D.N., Wootters, W.K. Evolution without evolution: Dynamics described by stationary observables.  
[2] Misner, C.W., Thorne, K.S., Wheeler, J.A. Gravitation（时钟与固有时操作定义）.  
[3] Mandelstam, S., Tamm, I.G. The uncertainty relation between energy and time in non-relativistic quantum mechanics.  
[4] 原子钟原理、频率标准与时间计量操作定义相关文献.  
[5] Hestenes, D. Clifford Algebra to Geometric Calculus.  
[6] Connes, A., Rovelli, C. Von Neumann algebra automorphisms and time-thermodynamics relation.

---

## 术语简表

| 符号 | 含义 |
|---|---|
| \(\tau\) | 相位流参数；数学层面演化标记，不可直接测量 |
| \(\boldsymbol\phi\) | 六维相位 1-矢量，嵌入 \(\mathcal{Cl}(0,6)\) |
| \(\rho_\phi\) | 标量相位投影，多矢量收缩结果，取值范围 \([-1,1]\) |
| \(\rho_\phi^2\) | 正定相位密度 |
| \(t_{\rm clock}\) | 操作物理时间；局域振荡器读出的时间刻度 |
| \(f(\tau)\) | 单调标定映射；\(f'(\tau)>0\) |
| \(f'(\tau)\) | 瞬时标定斜率 \(dt_{\rm clock}/d\tau\) |
| \(G_{\rm clock}\) | 钟子系统两点关联函数 |
| \(\sigma_{t,\rm quant}\) | 时钟本体量子不确定下限 |
| \(\mathcal S[C]\) | 路径 \(C\) 上的多矢量相位作用泛函 |
| \(\tilde u\) | 局域因果切矢（1-矢量） |
| \(\lrcorner\) | 克利福德左缩算子 |
| \(\Omega_0\) | 基准频率归一化常数 |
| \(\mathcal L\) | 多矢量拉格朗日密度 |
| \(\tilde{\boldsymbol\phi}(k)\) | 相位矢量傅里叶振幅 |

---

# 附录：频域完整形式、推导与归一化

## A1 约定与代数前置

本文采用六维欧氏克利福德代数。部分文献记为 \(\mathcal{Cl}(0,6)\) 或 \(\mathcal{Cl}(6,0)\)；本文以基矢满足

\[
e_i e_j+e_j e_i=2\delta_{ij}
\]

为准，即相位空间度量为 \((+,+,+,+,+,+)\)。

基：
\[
\{e_1,e_2,e_3,e_4,e_5,e_6\}.
\]

任意 1-矢量 \(\boldsymbol\phi\) 的模：
\[
|\boldsymbol\phi|=\sqrt{\boldsymbol\phi^2}.
\]
对任意多矢量 \(A\)，\(\langle A\rangle_0\) 表示取标量部分（0-矢量分量）。

对 1-矢量：
\[
\exp(\boldsymbol\phi)
=
\cos|\boldsymbol\phi|
+
\hat{\boldsymbol\phi}\sin|\boldsymbol\phi|,
\qquad
\hat{\boldsymbol\phi}=\frac{\boldsymbol\phi}{|\boldsymbol\phi|}.
\]
因此：
\[
\rho_\phi(\tau)
=
\big\langle e^{\boldsymbol\phi(\tau)}\big\rangle_0
=
\cos\big|\boldsymbol\phi(\tau)\big|.
\]
该式验证 \(\rho_\phi\in[-1,1]\)；正定相位密度取 \(\rho_\phi^2\)。

## A2 因果切矢、收缩与作用泛函

\(\tilde u\) 为因果切矢（1-矢量），代表局域参考演化方向；\(\lrcorner\) 为左内积；\(\mathcal S[C]\) 为路径 \(C\) 上的多矢量相位作用泛函，把角动量链路、相位扭转、傅里叶谱分量打包为多矢量值泛函。

完整频域表达式：

\[
\boxed{
t_{\rm clock}
=
\Omega_0^{-1}
\left\langle
\tilde u\lrcorner\,\mathcal S[C]
\right\rangle_0.
}
\]

\(\Omega_0\) 是归一化基准频率常数，用来把相位变化率换算为标准时间刻度，量纲为频率：
\[
[\Omega_0]=\text{频率}.
\]

物理含义：

1. \(\mathcal S[C]\)：沿角动量链路 \(C\) 累积的全部六维相位干涉、扭转、耦合多矢量作用；
2. \(\tilde u\lrcorner\,\mathcal S[C]\)：用局域因果方向筛选沿演化方向的分量；
3. \(\langle\cdot\rangle_0\)：多矢量收缩，高维相位信息坍缩为标量；
4. \(\Omega_0^{-1}\)：全局标定常数，完成相位到时间单位转换。

## A3 傅里叶频域分解

把六相位流在谱空间展开：

\[
\boldsymbol\phi(\tau)
=
\int d^6k\,
\tilde{\boldsymbol\phi}(\mathbf k)\,
e^{-I\omega_{\mathbf k}\tau}.
\]
其中 \(I\) 为赝标量单位；在选定标量复子空间可等价写成 \(e^{-i\omega_{\mathbf k}\tau}\)。\(\tilde{\boldsymbol\phi}(\mathbf k)\) 是六维相位矢量傅里叶振幅；\(\omega_{\mathbf k}\) 是各谱分量相位推进速率。

作用泛函频域版本：
\[
\mathcal S[C]
=
\int_C\mathcal L(\boldsymbol\phi,\dot{\boldsymbol\phi})\,d\tau
=
\int d^6k\int_C
\mathcal L_{\mathbf k}\,
e^{-I\omega_{\mathbf k}\tau}\,d\tau.
\]
\(\mathcal L\) 为多矢量形式拉格朗日密度，包含角动量通量、相位梯度、克利福德耦合项。

代入时间表达式：
\[
t_{\rm clock}
=
\Omega_0^{-1}
\left\langle
\tilde u\lrcorner
\left(
\int d^6k\int_C
\mathcal L_{\mathbf k}
e^{-I\omega_{\mathbf k}\tau}\,d\tau
\right)
\right\rangle_0.
\]

正文简式
\[
\rho_\phi=\big\langle e^{\boldsymbol\phi}\big\rangle_0
\]
等价于该积分在单驻相主导、弱耦合、近局域近似下的化简结果。

## A4 从完整形式退到正文简式

满足以下条件时，完整形式退化为正文简洁形式：

1. 单主导驻相；
2. 链路 \(C\) 局域，跨分量耦合扰动可忽略；
3. 因果切矢 \(\tilde u\) 对齐相位流主方向；
4. 基准频率 \(\Omega_0\) 吸收进标定映射 \(f(\tau)\)。

此时：
\[
\left\langle
\tilde u\lrcorner\,\mathcal S[C]
\right\rangle_0
\propto
\big\langle e^{\boldsymbol\phi(\tau)}\big\rangle_0
=
\rho_\phi(\tau).
\]
再通过单调映射：
\[
t_{\rm clock}=f(\tau),
\]
得到正文速率关系：
\[
\boxed{
\frac{d\rho_\phi}{dt_{\rm clock}}
=
\frac{1}{f'(\tau)}
\frac{d}{d\tau}
\big\langle e^{\boldsymbol\phi(\tau)}\big\rangle_0.
}
\]

**分工说明**：正文适合快速呈现物理机制；本附录形式适合数值计算、谱扫描、Regge 极限、Monte Carlo 相位扫描与参数校验。

## A5 归一化、量纲与开放边界

1. \(\Omega_0\) 不是自由拟合参数，由理论内最小闭环角动量（约化普朗克常数）与基础相位周期联合确定；
2. \(\tau\) 为无量纲相位流标记；\(t_{\rm clock}\) 具备时间量纲；
3. 当多通道相位强烈失谐、多条驻相路径竞争、闭环断裂融合频繁时，单分量驻相近似失效，不能只用 \(\rho_\phi=\cos|\boldsymbol\phi|\)，必须回到 \(\mathcal S[C]\) 的积分形式；
4. 开放问题：三代费米子重复机制、宇宙学常数绝对数值；本附录频域形式为后续数值搜索预留入口。

## A6 数值验算协议

1. 给定一组六相位函数 \(\phi_i(\tau)\)；
2. 计算 \(\boldsymbol\phi(\tau)\) 与 \(\langle e^{\boldsymbol\phi}\rangle_0\)；
3. 独立计算路径积分 \(\mathcal S[C]\)，代入完整时间表达式；
4. 在弱扰动驻相区对比两者输出，偏差小于预设阈值则一致性成立；
5. 扫描标定斜率 \(f'(\tau)\)，验证钟慢、红移效应的一阶修正。

## A7 符号对照

| 记号 | 含义 |
|---|---|
| \(\mathcal S[C]\) | 路径 \(C\) 上的多矢量相位作用泛函 |
| \(\tilde u\) | 局域因果切矢（1-矢量） |
| \(\lrcorner\) | 克利福德左缩算子 |
| \(\Omega_0\) | 基准频率归一化常数 |
| \(\mathcal L\) | 多矢量拉格朗日密度 |
| \(\tilde{\boldsymbol\phi}(\mathbf k)\) | 相位矢量傅里叶振幅 |
| \(\rho_\phi\) | 标量相位投影 |
| \(\rho_\phi^2\) | 正定相位密度 |
| \(f(\tau)\) | 局域时钟标定映射 |
| \(\sigma_{t,\rm quant}\) | 时钟本体量子不确定下限 |