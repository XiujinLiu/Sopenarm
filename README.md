# Sopenarm


<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/XiujinLiu/Sopenarm">
    <img src="images/sopenarm.jpg" alt="SOPENARM" height="200">
  </a>

  <h2 align="center">SOPENARM</h2>
  <h3 align="center">A Low-Cost Teleoperation System for OpenArm</h3>
  <h4 align="center">Xiujin Liu</h4>
  

 <p align="left">
  This repository presents a fully open-source, low-cost Teleoperation system designed for <a href = "https://openarm.dev/"> OpenArm </a>. Built to make robotic motion control more accessible and affordable, the system integrates off-the-shelf hardware, 3D-printed components, and open-source firmware to enable precise and reliable servo control with minimal cost. It emphasizes modularity, reproducibility, and ease of integration with OpenArm’s motion control framework, allowing users to quickly prototype, customize, and deploy their own robotic applications. Comprehensive documentation, including control scripts, configuration examples, and usage instructions, is provided to ensure seamless setup and adaptation for both research and educational use.
  This project would not have been possible without the earlier efforts. For more information about the prior works, please see the <a href="#acknowledgements">Acknowledgements</a> Section.
    </p>
</div>




```
@misc{grip4so1012025,
  author       = {Xiujin Liu},
  title        = {Sopemarm: A Low-Cost Teleoperation System for OpenArm},
  year         = {2025},
  publisher    = {GitHub},
  url          = {https://github.com/XiujinLiu/Sopenarm}
}
```

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#recommended-materials">Recommended Materials</a>
    </li>
    <li>
      <a href="#3d-printing-parts">3D Printing Parts</a>
    </li>
    <li>
      <a href="#arm-assembly-instruction">Arm Assembly Instruction</a>
    </li>
        <li>
      <a href="#pedestal-assembly-instruction">Pedestal Assembly Instruction</a>
    </li>
    <li>
      <a href="#urdf">URDF</a>
    </li>
    <li>
      <a href="#ros">ROS-Based Teleoperation</a>
    </li>
    <li>
      <a href="#dora">DORA-Based Teleoperation</a>
    </li>
    <li>
      <a href="#acknowledgements">Acknowledgements</a>
    </li>
    <li>
      <a href="#license">License</a>
    </li>
    <li>
      <a href="#questions-and-contributing">Questions and Contributing</a>
    </li>
  </ol>
</details>


<!-- Recommended Materials -->
## Recommended Materials

| Item                          | Quantity | price| Link                                                                 |
|--------------------------|----------|-----------|----------------------------------------------------------------------|
| USB-C Cable 2 pcs             | 1        |$7| [Amazon](https://www.amazon.com/Charging-etguuds-Charger-Braided-Compatible/dp/B0B8NWLLW2/?th=1)                        |
| Motor Control Board              | 2        |$10.6| [Amazon](amazon.com/Waveshare-Integrates-Control-Circuit-Supports/dp/B0CTMM4LWK/)                        |
| Table Clamp 4pcs             | 1       |$9| [Amazon](https://www.amazon.com/TAODAN-Trigger-Ratchet-Woodworking-Processes/dp/B0DJNXF8WH?rps=1&sr=1-18J)                        |
| M3 X 6 bolts 130 pcs             | 1        |$7| [Amazon](https://www.amazon.com/dp/B0F6BKNF4J?ref=fed_asin_title&th=1)                        |
| STS3215 Servo 7.4V, 1/345 gear (C001)             | 16        |$13.89| [Alibaba](https://www.alibaba.com/product-detail/Top-Seller-Low-Cost-Feetech-STS3215_1600999461525.html?spm=a2747.product_manager.0.0.11be71d2ARQb821)                        |
| Power Supply             | 1        |$10| [Amazon](https://www.amazon.com/Facmogu-Switching-Transformer-Compatible-5-5x2-1mm/dp/B087LY41PV/?th=1)                        |
| Total             |         |$276.44|   |
<p> * M2 - 6mm screws and cables are originally from motors, so they are not included in this table.</p>
<p> * The STS3215 servo motors used in the arm are available in two voltage variants. The 7.4 V model provides a stall torque of 16.5 kg·cm at 6 V (slightly lower when powered at 5 V), which is generally sufficient for most applications. The 12 V version, however, offers a higher stall torque of 30 kg·cm, making it a better choice for setups requiring force control (bilateral implementation).
If you plan to implement such functionality, you can purchase the 12 V model <a href = "https://www.alibaba.com/product-detail/6PCS-12V-30KG-STS3215-High-Torque_1601216757543.html"> here </a>. Please note that this configuration also requires a 12 V / 5 A (or higher) power supply instead of a 5 V one

<!-- 3D Printing Parts -->
## 3D Printing Parts
The arm is composed of several 3D-printed components that can be fabricated using a 3D printer (a Bamboo A1 printer with a standard nozzle in our case). We provide the complete STL files in the [stl](stl) folder. We also provide STL files for single parts, which are organized into ～individual_parts folder.

<!-- Arm Assembly Instruction -->
## Arm Assembly Instruction
We provide a comprehensive, step-by-step assembly guide to help you build the arm (left arm). You can find the image tutorial below:
<div align="center">
    <a href="images/arm_installation.jpg">
        <img src="images/arm_installation.jpg" alt="Installation Instruction" height="600">
    </a>
</div>



<!-- Pedestal Assembly Instruction -->
## Pedestal Assembly Instruction
Coming soon


<!-- Urdf -->
## URDF
The URDF file is provided in the [urdf](urdf) folder for use in simulation environments, allowing users to test and validate control strategies within ROS or other robotic simulators.

<!-- Ros -->
## ROS-Based Teleoperation
### Unileteral Control
coming soon
### Bileteral Control
coming soon

<!-- DORA -->
## DORA-Based Teleoperation
### Unileteral Control
coming soon
### Bileteral Control
coming soon


<!-- Acknowledgements -->
## Acknowledgements
This project presents an innovative low-cost teleoperation solution for <a href = "https://openarm.dev/"> openarm</a>. Its development was inspired by <a href = "https://huggingface.co/docs/lerobot/en/so101"> SO-101</a>. While grounded in prior work, this design introduces new mechanical configurations and control optimizations specifically tailored to the OpenArm system, enhancing performance, reliability, and accessibility for both research and educational applications. We sincerely acknowledge and thank the creators of the original work for their inspiration and valuable contributions to this project.


<!-- License -->
## License
This project is licensed under the [MIT License](LICENSE).


<!-- Questions and Contributing -->
## Questions and Contributing
If you have any questions or need assistance building the arm, please open an <a href="https://github.com/XiujinLiu/Sopenarm/issues/new/">issue</a>.

We welcome contributions to this repository, including new 3D models, improvements, or bug fixes. To contribute, please <a href="https://github.com/XiujinLiu/Sopenarm/fork">fork</a> this repository and submit a <a href="https://github.com/XiujinLiu/Sopenarm/compare">pull request</a> with your changes, or reach out <a href="mailto:jeanliu@umich.edu">jeanliu@umich.edu</a> directly.

# Sopenarm
