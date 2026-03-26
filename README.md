# 🤖 ETH Zurich Soft Robotics Hands — Open Source

> All 65 open-source repositories from [ETH Zurich's Soft Robotics Lab](https://srl.ethz.ch), organized by topic.
> Collected for personal study, reference, and experimentation.

**Original source:** [github.com/srl-ethz](https://github.com/srl-ethz)
**Lab website:** [srl.ethz.ch](https://srl.ethz.ch)
**ORCA Hand project:** [orcahand.com](https://www.orcahand.com) | [srl.ethz.ch/orcahand](https://srl.ethz.ch/orcahand.html)
**Research paper:** [arxiv.org/abs/2504.04259](https://arxiv.org/abs/2504.04259)

---

## ⭐ Highlights

| Project | What it is | Link |
|---------|-----------|------|
| ORCA Hand | Open-source 17-DoF dexterous robotic hand (<2000 CHF, build in 8 hours) | [orca_core](https://github.com/srl-ethz/orca_core) |
| Faive Gym | RL environment for robotic hands (IsaacGym) | [faive_gym_oss](https://github.com/srl-ethz/faive_gym_oss) |
| SRL IL | Imitation learning framework | [srl_il](https://github.com/srl-ethz/srl_il) |
| SORS | Physics-based soft robotics simulation (FEM) | [sors](https://github.com/srl-ethz/sors) |

---

## 📂 Repos by Category

### 🦾 ORCA Robotic Hand
The ORCA Hand is a tendon-driven, anthropomorphic hand with 17 DoF and integrated tactile sensors.
Build cost under 2,000 CHF. One person can assemble it in under 8 hours.

| Repo | Description | Language |
|------|-------------|----------|
| [orca_core](https://github.com/srl-ethz/orca_core) | Python control software for ORCA hand | Python |
| [orca_sim](https://github.com/srl-ethz/orca_sim) | Simulation environments for ORCA | Python |
| [orcahand_description](https://github.com/srl-ethz/orcahand_description) | URDF/MJCF robot models | — |
| [orca_retargeter](https://github.com/srl-ethz/orca_retargeter) | Teleoperation retargeting | Python |
| [orca-gym](https://github.com/srl-ethz/orca-gym) | RL gym environment for ORCA | Python |
| [orcahand_description_team3](https://github.com/srl-ethz/orcahand_description_team3) | Team 3 ORCA hand description | Python |
| [magnetic_sensing](https://github.com/srl-ethz/magnetic_sensing) | Magnetic sensing for joint angle prediction | — |

### 🤖 Robot Control & Hardware
| Repo | Description | Language |
|------|-------------|----------|
| [multipanda_ros2](https://github.com/srl-ethz/multipanda_ros2) | Franka Panda ROS2 controllers | C++ |
| [mobilerack-interface](https://github.com/srl-ethz/mobilerack-interface) | Mobile rack interface | C++ |
| [3d-soft-trunk-contact](https://github.com/srl-ethz/3d-soft-trunk-contact) | 3D soft arm control using rigid body model | C++ |
| [SoftTrunk](https://github.com/srl-ethz/SoftTrunk) | Soft trunk robot control | C++ |
| [rwr_system](https://github.com/srl-ethz/rwr_system) | Teleoperation, data collection & inference for dexterous hand | Python |

### 🧠 Machine Learning & Imitation Learning
| Repo | Description | Language |
|------|-------------|----------|
| [srl_il](https://github.com/srl-ethz/srl_il) | Imitation learning framework for robotics | Python |
| [faive_gym_oss](https://github.com/srl-ethz/faive_gym_oss) | RL environment for robotic hands in IsaacGym | Python |
| [IsaacLab_team1](https://github.com/srl-ethz/IsaacLab_team1) | Isaac Lab team 1 project | Python |
| [octo_srl](https://github.com/srl-ethz/octo_srl) | Fork of Octo model for SRL | Python |
| [droid](https://github.com/srl-ethz/droid) | Robot data collection/learning | Python |
| [mmvaeplus](https://github.com/srl-ethz/mmvaeplus) | Multi-modal VAE | Jupyter Notebook |

### 🌊 Simulation & Physics
| Repo | Description | Language |
|------|-------------|----------|
| [sors](https://github.com/srl-ethz/sors) | Physics-based simulation for soft robotics (FEM, contact) | C++ |
| [fishsim](https://github.com/srl-ethz/fishsim) | Stateless fluid model for underwater swimmers in MuJoCo | Python |
| [bilayered_optimization](https://github.com/srl-ethz/bilayered_optimization) | Bilayered optimization | C++ |
| [AquaROM](https://github.com/srl-ethz/AquaROM) | Shape optimization pipeline for soft swimming robots | MATLAB |
| [mujoco_xml_attacher](https://github.com/srl-ethz/mujoco_xml_attacher) | MuJoCo XML model attacher | Python |

### 👁️ Vision & Sensing
| Repo | Description | Language |
|------|-------------|----------|
| [Vision-Controlled-Jetting](https://github.com/srl-ethz/Vision-Controlled-Jetting) | Vision-controlled jetting project | JavaScript |
| [apriltag_detection](https://github.com/srl-ethz/apriltag_detection) | AprilTag detection | Python |

### 📚 All Other Repos
Browse the complete list of 65 repos directly:
🔗 [github.com/srl-ethz](https://github.com/srl-ethz)

---

## 🛠️ How to Download Everything

### Download ALL 65 repos at once (PowerShell on Windows)
```powershell
# Step 1: Install GitHub CLI from https://cli.github.com
# Step 2: Login
gh auth login

# Step 3: Create folder and clone all repos
mkdir D:\srl-ethz-repos
cd D:\srl-ethz-repos
gh repo list srl-ethz --limit 100 --json name --jq ".[].name" > repo_list.txt
Get-Content repo_list.txt | ForEach-Object { git clone "https://github.com/srl-ethz/$_.git" }
```

### Download a single repo
```bash
git clone https://github.com/srl-ethz/REPO_NAME.git
```

### Keep a repo updated
```bash
cd REPO_NAME
git pull
```

---

## 📖 Key Papers

| Paper | Topic | Link |
|-------|-------|------|
| ORCA Hand | Open-source 17-DoF dexterous robotic hand | [arxiv.org/abs/2504.04259](https://arxiv.org/abs/2504.04259) |
| SORS | Physics-based simulation for soft robotics | [sors repo](https://github.com/srl-ethz/sors) |
| FishSim | Sim-to-real for underwater swimmers | [fishsim repo](https://github.com/srl-ethz/fishsim) |

---

## 📝 Notes

- All repos belong to [srl-ethz](https://github.com/srl-ethz) (ETH Zurich Soft Robotics Lab)
- Most repos use **MIT License** or **Creative Commons** (check each repo for details)
- All 65 repos are also downloaded locally at `D:\srl-ethz-repos\`
- Last updated: March 2026

---

*Organized by [Githarry003](https://github.com/Githarry003) for learning and research purposes.*
