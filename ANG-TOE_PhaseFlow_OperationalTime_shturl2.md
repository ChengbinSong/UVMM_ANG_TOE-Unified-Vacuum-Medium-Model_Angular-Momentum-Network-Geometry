# 相位流与操作物理时间——基于六相位闭环‑克利福德‑傅里叶合成模型

**作者**：宋承斌
repository: "[https://github.com/ChengbinSong/UVMM_ANG_TOE-Unified-Vacuum-Medium-Model_Angular-Momentum-Network-Geometry)"
doi: "https://doi.org/10.5281/zenodo.24686092"


> 更新说明：修正术语，将「标量相位密度」改为**标量相位投影**；区分 $\rho_\phi$（可正可负，干涉相干投影）与 $\rho_\phi^2$（正定相位密度）；正文采用精简公式，完整频域形式移至附录；符号自洽统一。

## 摘要
时间存在两层截然不同的含义：**数学层面的相位流参数**，以及**实验操作层面由物理振荡器读出的物理时间**。本文依托六相位闭环‑克利福德‑傅里叶合成模型框架展开论述。

相位流参数$\tau$是描述量子态整体相位演化的理论标记，属于数学脚手架，本身不可直接测量，没有实验读数；即便所有物理时钟全部失效，相位流仍然保留数学自洽性。

真正可观测的物理时间$t_{\rm clock}$，必须由局域驻相量子闭环构成的物理振荡器（例如原子钟）通过振荡周期计数读出。二者由单调动力学标定映射 $t_{\rm clock}=f(\tau),\ f'(\tau)>0$ 建立联系。线性标定仅在弱引力、低拓扑涨落的局域惯性区域近似成立；引力红移、钟慢效应、宇宙学红移，不改变底层相位流，而是体现为不同局域子系统标定映射的斜率差异。

借助克利福德代数多矢量标量投影收缩机制，可以统一理解量子力学演化时间与相对论固有时：二者是同一底层六相位几何干涉结构在不同局域标定下的表象。时钟本身服从相位‑角动量不确定关系，存在无法消除的本体量子精度下限。寿命‑线宽、量子速度极限等物理约束，在标定变换下保持不变。当闭环大量融合断裂，驻相条件破坏，物理时间概念失效，但相位流依旧在理论中存在。

**关键词**：涌现时间；相位流；操作时间；时钟标定；克利福德代数；标量相位投影；量子演化；固有时；被动相位阵列

---

## 1 引言
在绝大多数经典与量子理论中，时间直接作为基础几何坐标或者哈密顿演化参数。但涌现时间研究提醒我们：“理论公式里的演化参数”不等同于“实验室钟表读出的时间”。

在六相位闭环‑克利福德‑傅里叶合成模型中，本体自由度是六组角动量相位，**时间不是基础本体自由度**。模型引入全局相位流参数$\tau$驱动克利福德‑傅里叶量子态演化；但$\tau$本身不能被仪器测量。

可观测的物理时间，必须由系统内部的局域物理子系统（驻相闭环构成的原子振荡器）操作定义。本文梳理这套双层时间的逻辑、数学形式、时间起源、量子与相对论统一、时钟误差预算，以及主观时间的类比图像。

> 重要区分：
> 1. **相位流参数 $\tau$**：数学层面演化标记，不可读；
> 2. **操作物理时间 $t_{\rm clock}$**：原子钟周期计数，实验可观测刻度。

## 2 相位流：数学层面的演化参数
量子态在相位流上的克利福德‑傅里叶演化形式：
$$
\Psi_\tau(\phi,\chi)
=
\int\frac{d^3k}{(2\pi)^{3/2}}\sum_{m\in\mathbb Z^3}
e^{i\mathbf k\cdot\phi+im\cdot\chi}U(\chi)\,
e^{-iE_{\mathbf k,m}\tau/\hbar}
P_+\hat\Psi(\mathbf k,m).
$$
\(谱定义能量：\)
$$
E_n=\hbar\frac{d\theta_n}{d\tau}.
$$

### 相位流参数$\boldsymbol{\tau}$核心性质
1. $\tau$ 是**量子态整体相位推进的标记参数**，属于理论数学脚手架，**不属于模型的物理本体自由度**。
2. **没有任何实验装置可以直接测量$\tau$的数值，不存在$\tau$的读数**。
3. $\tau$自身没有量子涨落；全部量子涨落来自量子态$\Psi_\tau(\phi,\chi)$内部相位与角动量的弥散。
4. 即便物理环境极端，所有物理时钟全部崩坏，$\tau$依旧可以做数学上的演化；**数学流存在 ≠ 存在可感知的物理时序**。
5. $\tau$不自带“秒”这类物理单位；物理单位只能通过物理振荡器标定引入。

> 误区警示：不要把$\tau$理解为牛顿绝对时间。它只是量子态相位的流标记，不是宇宙的物理背景时间。

## 3 时间起源：克利福德多矢量相位收缩
底层本体自由度为六组带方向的角动量相位，嵌入克利福德代数 $\mathcal{Cl}(0,6)$，正交基 $\{e_1,e_2,e_3,e_4,e_5,e_6\}$，满足正交关系：
$$
e_i e_j + e_j e_i = 2\delta_{ij}.
$$
六相位构成 1‑矢量：
$$
\boldsymbol{\phi}(\tau)=\sum_{i=1}^6 \phi_i(\tau)\,e_i.
$$

构造克利福德指数，承载全部相位干涉、扭转、取向信息：
$$
\exp\big(\boldsymbol{\phi}(\tau)\big).
$$
该指数展开后包含标量、1‑矢量、双矢量直至 6‑体积元各阶多矢量分量，保留六个相位之间全部几何耦合关系。

定义**标量相位投影**：提取多矢量的标量部分（0‑矢量分量）
$$
\rho_\phi(\tau)
=\left\langle \exp\big(\boldsymbol{\phi}(\tau)\big) \right\rangle_0.
$$
$\langle\cdots\rangle_0$：克利福德代数标量投影算子，完成矢量相位向标量的收缩。
$\rho_\phi\in[-1,1]$，正负代表相位干涉同向或反向；若需要正定相位密度，可取 $\rho_\phi^2$。

标量相位投影相对于相位流的变化率：
$$
\dot{\rho}_\phi
=\frac{d\rho_\phi(\tau)}{d\tau}.
$$
该速率是局域可操作物理时间、生物主观时间的生成基础。

局域驻相闭环钟子系统（原子钟、神经振荡被动采样阵列）建立单调标定映射 $t_{\rm clock}=f(\tau),\ f'(\tau)>0$，把相位投影变化速率换算为仪器可读或主观感知的时间流速：
$$
\frac{dt_{\rm clock}}{d\tau}=f'(\tau).
$$
于是物理时间变化率：
$$
\frac{d\rho_\phi}{dt_{\rm clock}}
=\frac{\dot{\rho}_\phi}{f'(\tau)}.
$$

> 物理陈述：
> 不存在独立的时间本体。时间起源于六维带方向角动量相位的几何干涉，经由克利福德多矢量标量收缩得到标量相位投影；标量相位投影随相位流的变化率，再由局域振荡闭环标定，生成可操作的物理时间。人脑被动全局采样相位信号，以神经振荡作为内部相干基准，实现同一套收缩机制，产生主观时间流逝感。

### 建模工具备注（本节）
1. $\mathcal{Cl}(0,6)$ 克利福德代数：承载六相位多矢量耦合；
2. 克利福德指数映射：实现多矢量相位干涉；
3. 标量部分投影 $\langle\cdots\rangle_0$：核心收缩算子，高维矢量相位 → 标量相位投影；
4. 流参数微分：定义相位投影变化速率；
5. 单调标定映射 $f(\tau)$：区分数学相位流与操作物理时间，对应时钟校准、引力/拓扑漂移；
6. 完整频域形式 $t=\Omega_0^{-1}\langle\tilde u\lrcorner\,\mathcal S[C]\rangle_0$ 置于附录。

## 4 统一表述：量子演化时间与相对论固有时
底层不变结构：全局相位流参数 $\tau$，它是模型的数学演化标记，不具备局域时钟读数，不随洛伦兹变换伸缩。

### 量子力学一侧
量子态演化由相位流驱动：
$$
\frac{d\Psi}{d\tau}
= -\frac{i}{\hbar}\,\hat H \,\Psi.
$$
这里的演化参数是 $\tau$。常规量子力学写的薛定谔时间 $t_Q$，是局域稳定时钟给出的标定：
$$
t_Q = f_Q(\tau).
$$
在弱引力、惯性近似下为线性标定：$t_Q = k_Q \tau$。标准量子力学的时间是局域时钟读出的操作时间，不是底层相位流本身。

量子不确定关系、寿命‑线宽关系、量子速度极限，全部是在这套标定后的时间上写出；它们在相位流 $\tau$ 上的形式保持自洽，标定变换只重新刻度，不破坏约束结构。

### 相对论一侧
相对论的固有时 $\tau_{\text{proper}}$，就是局域时钟沿着自身世界线的标定读出：
$$
\tau_{\text{proper}} = f_{\text{prop}}(\tau).
$$
不同观者、不同引力势、不同速度，对应不同的标定函数 $f_{\text{prop}}$，斜率 $f'_{\text{prop}}(\tau)$ 区分钟慢、引力红移。

度规只是描述不同局域标定映射之间的变换关系，并不修改底层相位流上的相位演化 $\boldsymbol{\phi}(\tau)$。
也就是说：洛伦兹变换、等效原理，是**局域时钟之间的标定转换规则**，不是相位流本身被拉伸或者压缩。

### 统一核心式子
对任意局域稳定驻相闭环时钟，不管是量子实验用的原子钟，还是相对论观者的固有时钟：
$$
t_{\text{local}} = f(\tau),\quad f'(\tau)>0,\quad
\frac{d t_{\text{local}}}{d\tau} = f'(\tau),\quad
\frac{d\rho_\phi}{d t_{\text{local}}}
= \frac{\dot\rho_\phi}{f'(\tau)}.
$$

- 量子力学：习惯取一个近似不变的 $f'$，把 $t_{\text{local}}$ 当成均匀时间参数；
- 广义相对论：允许 $f'$ 随世界线位置、引力势变化，固有时沿世界线积分；
- 底层不变量：$\boldsymbol{\phi}(\tau),\rho_\phi(\tau),\dot\rho_\phi$。

### 物理结论
量子力学的时间、相对论固有时，不是两种完全不同的时间本体。它们是同一底层相位流结构在不同局域时钟标定下的操作表象：
- 量子力学侧重态随局域时钟的演化、相位不确定；
- 相对论侧重不同观者之间标定斜率的变换；
- 底层不变量：六相位多矢量干涉与收缩得到的标量相位投影及其变化率。

## 5 操作物理时间：局域闭环振荡器的读出
物理时间不能凭空存在，它依赖**局域驻相闭环钟子系统**。原子内部能级振荡对应满足驻相、角动量局域化条件的一组相位闭环。

钟子系统可观测量：
$$
\hat{\mathcal O}_{\rm clock}(\tau)=\sum_n \mathcal O_n e^{-iE_n\tau/\hbar}.
$$
两点自关联函数：
$$
G_{\rm clock}(\tau,\tau')
=\langle\Psi|\hat{\mathcal O}_{\rm clock}^\dagger(\tau)\,\hat{\mathcal O}_{\rm clock}(\tau')|\Psi\rangle.
$$

一个物理振荡器能够充当时钟，必须全部满足条件：
1. 驻相局域化条件 $\sigma_L\ll|\bar L|$，闭环很少发生融合、断裂；
2. 环境耦合弱，退相干可控；
3. 关联函数可化简为仅依赖流参数差：$G_{\rm clock}(\tau,\tau')=G_{\rm clock}(\tau-\tau')$；
4. 振荡模式稳定，周期具备可重复性。

> $t_{\rm clock}$就是操作意义的物理时间，也就是原子钟输出的时间刻度。**不存在脱离物理振荡闭环的裸物理时间。**

## 6 不确定关系与时钟总误差预算
钟子系统的相位、共轭角动量服从本体的相位‑角动量不确定关系：
$$
\sigma_{\phi_{\rm clock}}\,\sigma_{L_{\rm clock}} \gtrsim \frac{\hbar}{2}.
$$
由此导出时钟**本体量子时间不确定下限**（原理上不可消除）：
$$
\sigma_{t,\rm quant} \gtrsim \frac{\hbar}{2\sigma_{L_{\rm clock}}}\left|\frac{dt_{\rm clock}}{d\phi_{\rm clock}}\right|.
$$

时钟总误差包含四项近似统计独立来源：
1. $\boldsymbol{\sigma_{t,\rm quant}}$：本体相位‑角动量不确定，硬理论下限；提高时钟精度必然增大对周围环境的角动量扰动，不存在无限精确又无扰动的时钟。
2. $\boldsymbol{\sigma_{t,\rm fourier}}$：有限观测窗口带来的傅里叶频谱分辨极限。
3. $\boldsymbol{\sigma_{t,\rm drift}}$：标定斜率漂移；来源：引力势、相对运动、局部拓扑涨落。
$$
\sigma_{t,\rm drift} \sim \left|\frac{\Delta f'}{f'}\right| T_{\rm obs}.
$$
4. $\boldsymbol{\sigma_{t,\rm deco}}$：环境耦合带来退相干附加噪声，可以屏蔽但无法完全消除。

总误差平方合成：
$$
\sigma_{t,\rm total}^2
\gtrsim
\sigma_{t,\rm quant}^2
+\sigma_{t,\rm fourier}^2
+\sigma_{t,\rm drift}^2
+\sigma_{t,\rm deco}^2.
$$

> 失效判据：当闭环大量融合断裂，驻相条件破坏，上式不再成立；**物理时间概念失效，但相位流$\tau$仍然保有数学定义。**

## 7 能量‑演化时间关系；标定变换不变性
本模型中物理时间不是厄米算符，因此不把 $\sigma_E\sigma_t\ge\hbar/2$ 当作基础公理。使用量子速度极限、傅里叶分辨、寿命‑线宽关系等操作形式。

流表象下量子速度极限：
$$
\tau_\perp \ge \frac{\pi\hbar}{2\Delta E_\tau}.
$$

在线性标定 $t_{\rm clock}=k\tau$：
$$
\Delta E_t=\frac{\Delta E_\tau}{k},\quad \Delta t_{\rm evol}=k\Delta\tau_{\rm evol}.
$$
乘积保持不变：
$$
\Delta E_t \Delta t_{\rm evol}= \Delta E_\tau \Delta\tau_{\rm evol}.
$$

不稳定粒子，流表象演化：
$$
\Psi_\tau \propto e^{-iE_0\tau/\hbar} e^{-\Gamma_\tau \tau/(2\hbar)}.
$$
线性标定后物理衰变宽度 $\Gamma_t=\Gamma_\tau/k$，物理寿命 $\tau_{\rm life,phys}=k\hbar/\Gamma_\tau$，寿命‑宽度乘积对标定不变：
$$
\Gamma_t \cdot \tau_{\rm life,phys}\sim \hbar.
$$

> 标定映射只是翻译语言，把数学相位流的关系翻译为实验室可观测的量，**不会改变底层物理约束**。

非线性情形下，仅在很小的局部邻域维持上述乘积关系，全局不再是常数。

## 8 宇宙学应用：全局相位流与局域时钟分化
相位流参数$\tau$是全希尔伯特空间的全局数学参数。**宇宙没有普适全局标定系数$k_{\rm global}$。**
宇宙中每一处局域钟子系统拥有自己的映射 $t_{\rm clock,i}=f_i(\tau)$。

在宇宙大尺度均匀各向同性近似下，可以对大量远离引力束缚的局域钟做统计平均，构造**拟合共动宇宙时**：
$$
\bar t_{\rm cosmo}= \langle t_{\rm clock,i}\rangle_{\text{宇宙大尺度平均}}.
$$
$\bar t_{\rm cosmo}$ 只是统计拟合量，不是宇宙本体自带的时间；早期宇宙闭环大量产生湮灭，很多子系统不再满足时钟条件，该拟合失效。

### 宇宙红移推导
发射端光源标定 $t_e=f_e(\tau)$，接收观测者标定 $t_o=f_o(\tau)$；同一光子对应相位流间隔$\Delta\tau$。
发射物理周期：$\Delta t_e=f_e'\Delta\tau$；接收物理周期：$\Delta t_o=f_o'\Delta\tau$。

红移定义：
$$
1+z=\frac{\Delta t_o}{\Delta t_e}=\frac{f_o'}{f_e'}.
$$
在标准FRW宇宙，标定斜率正比尺度因子 $f'\propto a(\tau)$，恢复标准宇宙红移 $1+z=\dfrac{a_o}{a_e}$。

若叠加局部拓扑涨落带来标定斜率相对扰动 $\epsilon_{\rm top}=\Delta f'/f'$，得到一阶修正：
$$
\frac{\delta z}{1+z}\simeq \epsilon_{{\rm top},o}-\epsilon_{{\rm top},e}.
$$

> 宇宙红移的物理图像：底层相位流间隔不变；红移来源于发射端与接收端两套局域时钟标定斜率的比值差异。

## 9 讨论：主观时间、被动相位阵列与其他方案对比
人的主观时间生成机制更接近被动雷达或被动声呐阵列：不存在主动向外发射探测波的环节，仅对传入的全局相位信号做多通道采样；以内部神经集群振荡作为相干基准，比对各路信号的相位相对变化，叠加、低通收缩为标量相位投影，形成时序感知。事件先后与变化速率由全局相位相对变化统计得到，不依赖单一外部时钟。主观时间的非线性、注意力加权、情绪调制，等价于被动阵列的自适应增益与相干积分策略。

矢量相位收缩为标量有多条数学路线：圆形统计适合工程相位平均、相位约化适合耦合振荡集群、克利福德多矢量投影适合底层几何本体。本文底层选用克利福德代数方案，是因为它天然承载相位方向、双矢量扭转信息，再由标量投影完成收缩。

和其他涌现时间方案对比：
1. **Page‑Wootters机制**：无外部演化参数，施加全局约束$H|\Psi\rangle=0$，时间完全来自子系统纠缠。本体更加简约，但处理粒子衰变、散射等低能计算非常复杂。
2. **本文方案**：保留相位流$\tau$作为数学脚手架，不施加全局零哈密顿约束；物理可观测时间依旧全部来自局域子系统的关联与振荡器读出。
> 取舍：牺牲本体的完全无外部参数，换取低能粒子物理可计算性，适合面向实验预言的低能有效模型。

关键告诫：
- $\tau$ ≠ 物理时间；
- 物理时间是**操作导出量**，依赖真实物理振荡器；
- 时序的失效不等于理论演化描述消失。

## 10 结论
1. 相位流参数$\tau$是量子态相位演化的**纯数学标记**，不可直接测量；即使全部时钟崩坏，仍然保持数学自洽。
2. 可观测物理时间$t_{\rm clock}$，起源于六维带方向角动量相位的几何干涉，依靠克利福德多矢量标量投影给出标量相位投影；再由局域驻相闭环振荡器（原子钟）通过周期计数操作读出，依靠单调动力学标定映射 $t_{\rm clock}=f(\tau),\ f'(\tau)>0$ 和相位流联系。如需正定相位密度，可取 $\rho_\phi^2$。
3. 这套框架统一量子演化时间与相对论固有时：二者是同一底层相位结构在不同局域标定下的操作表象；量子侧侧重态演化，相对论侧侧重观者之间标定斜率变换。
4. 时钟受相位‑角动量不确定关系约束，存在不可消除的本体量子精度下限；时钟精度越高，对环境扰动越强。人脑被动全局采样相位信号，以同类收缩机制产生主观时间流逝感。
5. 钟慢效应、引力红移、宇宙学红移，不是相位流本身改变，而是不同局域子系统标定映射的斜率发生差异。
6. 量子速度极限、寿命‑线宽等物理约束，在标定变换下保持不变。强耦合、闭环大量湮灭时物理时间失效，相位流依旧存在。

---

## 参考文献提示（正式发表填充）
[1] Page, D.N., Wootters, W.K. Evolution without evolution: Dynamics described by stationary observables.
[2] Misner‑Thorne‑Wheeler, 引力论，时钟、固有时操作定义。
[3] Mandelstam, S., Tamm, I. G. The uncertainty relation between energy and time in non-relativistic quantum mechanics.
[4] 原子钟原理，频率标准与时间计量操作定义。
[5] Hestenes, D. Clifford Algebra to Geometric Calculus.

## 术语简表
|符号 |含义 |
|---|---|
|$\tau$ |相位流参数；数学层面演化标记，不可直接测量 |
|$\boldsymbol{\phi}(\tau)$ |六维相位1‑矢量，嵌入 $\mathcal{Cl}(0,6)$ |
|$\rho_\phi(\tau)$ |标量相位投影，多矢量收缩结果，取值范围 $[-1,1]$ |
|$\rho_\phi^2$ |正定相位密度 |
|$t_{\rm clock}$ |操作物理时间；局域振荡器读出的时间刻度 |
|$f(\tau)$ |单调标定映射；$t_{\rm clock}=f(\tau),\ f'>0$ |
|$f'(\tau)$ |瞬时标定斜率 $df/d\tau$ |
|$G_{\rm clock}(\tau,\tau')$ |钟子系统两点关联函数 |
|$\sigma_{t,\rm quant}$ |时钟本体量子不确定下限 |

## 附录（预留）
# 附录：频域完整形式、推导与归一化
## A1 约定与代数前置
本文采用 $\mathcal{Cl}(0,6)$，度量符号为 $(----++)$，基 $\{e_1,e_2,e_3,e_4,e_5,e_6\}$，满足
$$
e_i e_j + e_j e_i = 2\delta_{ij}.
$$
任意 1‑矢量 $\boldsymbol{\phi}$ 的模：$|\boldsymbol{\phi}|=\sqrt{\boldsymbol{\phi}^2}$。对任意多矢量 $A$，$\langle A\rangle_0$ 表示取标量部分（0‑矢量分量），即标量投影算子。

对 1‑矢量 $\boldsymbol{\phi}$，克利福德指数展开：
$$
\exp(\boldsymbol{\phi})
=\cos|\boldsymbol{\phi}|
+\hat{\boldsymbol{\phi}}\,\sin|\boldsymbol{\phi}|,
\quad \hat{\boldsymbol{\phi}}=\frac{\boldsymbol{\phi}}{|\boldsymbol{\phi}|},\ \boldsymbol{\phi}\neq 0.
$$
因此标量相位投影直接为
$$
\rho_\phi(\tau)
=\big\langle e^{\boldsymbol{\phi}(\tau)}\big\rangle_0
=\cos\big|\boldsymbol{\phi}(\tau)\big|.
$$
该式验证了 $\rho_\phi\in[-1,1]$；正定相位密度可取 $\rho_\phi^2$。

## A2 因果切矢、收缩与作用泛函记号
$\tilde u$ 为因果切矢（1‑矢量），代表局域参考演化方向；$\lrcorner$ 是左缩（左内积）；$\mathcal \(\mathcal S[C]\)$ 为路径 $C$ 上的相位作用泛函，将角动量链路、相位扭转、傅里叶谱分量打包为多矢量值泛函。

正文简式是收缩后取标部的结果；完整频域表达式：
$$
t_{\rm clock}
=\Omega_0^{-1}\left\langle
\tilde u \lrcorner \,\mathcal \(\mathcal S[C]\)
\right\rangle_0.
$$
$\Omega_0$ 是归一化基准频率常数，用来把相位变化率换算为标准时间刻度，量纲：$[\Omega_0]=\text{频率}$。

物理含义：
1. $\mathcal \(\mathcal S[C]\)$：沿角动量链路 $C$ 累积全部六维相位干涉、扭转、耦合的多矢量作用；
2. $\tilde u \lrcorner \mathcal \(\mathcal S[C]\)$：用局域因果方向筛选出沿演化方向的分量；
3. $\langle\cdot\rangle_0$：多矢量收缩，高维相位信息坍缩为标量；
4. $\Omega_0^{-1}$：全局标定常数，完成相位 → 时间单位转换。

## A3 傅里叶频域分解
把六相位流在谱空间展开：
$$
\boldsymbol{\phi}(\tau)
=\int d^6k\,\tilde{\boldsymbol{\phi}}(\mathbf k)\,e^{-i\omega_\mathbf k \tau}.
$$
$\tilde{\boldsymbol{\phi}}(\mathbf k)$ 是六维相位矢量的傅里叶振幅；$\omega_\mathbf k$ 是各谱分量对应的相位推进速率。

作用泛函的频域版本：
$$
\mathcal \(\mathcal S[C]\)
= \int_C \mathcal \(\mathcal L\)(\boldsymbol{\phi},\dot{\boldsymbol{\phi}})\,d\tau
= \int d^6k \int_C \mathcal \(\mathcal L\)_\mathbf k \,e^{-i\omega_\mathbf k \tau}\,d\tau,
$$
$\mathcal \(\mathcal L\)$ 为多矢量形式拉格朗日密度，包含角动量通量、相位梯度、克利福德耦合项。

代入时间表达式：
$$
t_{\rm clock}
=\Omega_0^{-1}\left\langle
\tilde u \lrcorner
\left(\int d^6k \int_C \mathcal \(\mathcal L\)_\mathbf k \,e^{-i\omega_\mathbf k \tau}\,d\tau\right)
\right\rangle_0.
$$
正文简式 $\rho_\phi=\langle e^{\boldsymbol{\phi}}\rangle_0$ 等价于该积分在**单驻相主导、弱耦合、近局域近似**下的化简结果。

## A4 从完整形式退到正文简式
在满足以下条件时，完整形式可以退化为正文简洁形式：
- 单主导驻相；
- 链路 $C$ 局域，跨分量耦合扰动可忽略；
- 因果切矢 $\tilde u$ 对齐相位流主方向；
- 基准频率 $\Omega_0$ 吸收进标定映射 $f(\tau)$。

此时：
$$
\left\langle \tilde u \lrcorner \mathcal \(\mathcal S[C]\) \right\rangle_0
\propto \big\langle e^{\boldsymbol{\phi}(\tau)}\big\rangle_0
=\rho_\phi(\tau).
$$
再通过单调映射 $t_{\rm clock}=f(\tau)$，得到正文速率关系：
$$
\frac{d\rho_\phi}{dt_{\rm clock}}
=\frac{1}{f'(\tau)}\frac{d}{d\tau}\big\langle e^{\boldsymbol{\phi}(\tau)}\big\rangle_0.
$$

> 分工说明：
> 正文适合快速呈现物理机制；本附录形式适合做数值计算、谱扫描、Regge 极限、Monte Carlo 相位扫描与参数校验。

## A5 归一化、量纲与开放边界
1. $\Omega_0$ 不是自由拟合参数，由理论内最小闭环角动量（约化普朗克常数）与基础相位周期联合确定；
2. $\tau$ 无量纲相位流标记；$t_{\rm clock}$ 具备时间量纲；
3. 当多通道相位强烈失谐、多条驻相路径竞争、闭环断裂融合频繁时，单分量驻相近似失效，不能只用 $\rho_\phi=\cos|\boldsymbol{\phi}|$，必须回到 $\mathcal \(\mathcal S[C]\)$ 的积分形式；
4. 开放问题：三代费米子重复机制、宇宙学常数绝对数值，本附录的频域形式为后续数值搜索预留入口。

## A6 数值验算协议（附录备查）
校验流程：
1. 给定一组六相位函数 $\phi_i(\tau)$；
2. 计算 $\boldsymbol{\phi}(\tau)$，计算 $\langle e^{\boldsymbol{\phi}}\rangle_0$；
3. 独立计算路径积分 $\mathcal \(\mathcal S[C]\)$，代入完整时间表达式；
4. 在弱扰动驻相区对比两者输出，偏差小于预设阈值则一致性成立；
5. 扫描标定斜率 $f'(\tau)$ 的变化，验证钟慢、红移效应的一阶修正。

## A7 符号对照（附录专用）
|记号|含义|
|---|---|
|$\mathcal \(\mathcal S[C]\)$|路径 $C$ 上多矢量相位作用泛函|
|$\tilde u$|局域因果切矢（1‑矢量）|
|$\lrcorner$|克利福德左缩算子|
|$\Omega_0$|基准频率归一化常数|
|$\mathcal \(\mathcal L\)$|多矢量拉格朗日密度|
|$\tilde{\boldsymbol{\phi}}(\mathbf k)$|相位矢量傅里叶振幅|
