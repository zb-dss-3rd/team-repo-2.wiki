# 목차
1. Methods of 3D Objext Detection
2. Point Net
3. Point Net ++
4. Laser Net
5. PointPillars
6. Epilogue


# 1. Methods of 3D Objext Detection

- Region Proposal based methods
  - Multi-View based methods
  - Segmentation based methods 
  - Frustum based methods
- Single Shot Methods
  - BEV (Bird’s Eye View) based methods
  - Discretization based methods
  - The point-based methods
- Kitti 데이터셋에서의 각 방식의 평균 Precision

**[Comments]**
- 방식에 따라 데이터 처리 속도와 정확도에서 차이가 있으므로 적용하고자 하는 분야에 적합한 방식을 고려해야 할 것.
  - 예를 들어 아무리 정확도가 높아도 처리 속도가 느리다면 도로 상황을 빠르게 인지해야 하는 자율 주행 분야에 적용하기 부적절하다.

- 모든 방식에서 평균 Precision 점수가 Object에 따라 차이를 보이는 것은 사용 데이터셋이 도로 주행용 데이터셋이기 때문으로 예상된다.
  - 즉, 적용하고자 하는 분야에 적절한 데이터셋 확보도 고려해야 할 것.

**[Reference]**

참고 논문: [Deep Learning for 3D Point Clouds: A Survey](https://arxiv.org/pdf/1912.12033.pdf) 

참고 기사: [3D point clouds bounding box detection and tracking (PointNet, PointNet++, LaserNet, Point Pillars and Complex Yolo) — Series 5 (Part 1)](https://medium.com/@a_tyagi/3d-point-clouds-bounding-box-detection-and-tracking-pointnet-pointnet-lasernet-point-pillars-9439af14dfba)

# 2. Point Net

- 입력 방식
- 포인트 클라우드의 특성
  - Permutation Invariance
  - Geometric Transformation Invariance
- 포인트 클라우드의 특성을 활용한 PointNet의 데이터 처리 결과

**[Comments]**
- PointNet에서 Class label 생성에 사용하는 feature의 수는 1024개.
  - feature의 개수를 많이 가져 갈수록 정확도가 높아지지만 속도는 느려진다는 점을 생각하면 1024개라는 숫자는 최적화를 위한 선택으로 보인다.

**[Reference]**

참고 논문: [PointNet: Deep Learning on Point Sets for 3D Classification and Segmentation](https://arxiv.org/pdf/1612.00593.pdf)

참고 기사: [Point Net — 3D point clouds bounding box detection and tracking (PointNet, PointNet++, LaserNet, Point Pillars and Complex Yolo) — Series 5 (Part 2)](https://medium.com/@a_tyagi/3d-point-clouds-bounding-box-detection-and-tracking-pointnet-pointnet-lasernet-point-pillars-72b98b6a376e)

# 3. Point Net ++

- PointNet의 단점과 PointNet++에서 이 단점을 보완한 방식
- PointNet++ 구성
  - The Sampling layer
  - The Grouping layer
  - The PointNet layer
- Multi-Scale Grouping
- PointNet++의 Classification 방식
- PointNet++의 Segmentation 방식

**[Comments]**
- 하나의 데이터를 여러 sub-sample로 나누어 처리하는 방식으로 정확도를 높인다는 점에서 Ensemble 기법 중 BAGGING 방식과 유사해 보인다.

**[Reference]**

참고 논문: [PointNet++: Deep Hierarchical Feature Learning on Point Sets in a Metric Space](https://arxiv.org/pdf/1706.02413.pdf)

참고 기사: [PointNet++ — 3D point clouds bounding box detection and tracking (PointNet, PointNet++, LaserNet, Point Pillars and Complex Yolo) — Series 5 (Part 3)](https://medium.com/@a_tyagi/pointnet-3d-point-clouds-bounding-box-detection-and-tracking-pointnet-pointnet-lasernet-33c1c0ed196d)

# 4. Laser Net

- Built for LiDARs and Self Driving Cars
- Leveraging the power of CNNs
- LaserNet 구성
- Mean Shift Clustering
- Adaptive Non-Maximum Suppression
- Dataset 규모에 따른 성능 차이

**[Comments]**
- 우리 프로젝트를 생각해 볼 때, Adaptive Non-Maximum Suppression에 대한 내용은 추후 추가 조사가 필요할 수도 있어 보인다.
  - 바운딩 박스는 겹치지 않아야 하지만 예측의 불확실성으로 인해 겹치는 경우가 발생할 수 있다.
  - 우리가 Pose Estimation 하고자 하는 대상 Object 중 유사한 모양과 크기의 Object들이 겹쳐있는 경우에 이런 상황이 발생할 수 있을 것으로 예상된다.
  - 이렇게 바운딩 박스가 겹치는 경우, 각 대상을 잘 구분해야 하기 때문에 이 부분을 염두에 두고 추후 필요시 좀 더 깊게 공부할 것.

**[Reference]**

참고 논문: [LaserNet: An Efficient Probabilistic 3D Object Detector for Autonomous Driving](https://arxiv.org/abs/1903.08701)

참고 기사: [LaserNet — 3D Point Clouds Bounding Box Detection and Tracking (PointNet, PointNet++, LaserNet, Point Pillars and Complex Yolo) — Series 5 (Part 4)](https://medium.com/swlh/lasernet-3d-point-clouds-bounding-box-detection-and-tracking-pointnet-pointnet-lasernet-c7ec5c2af78a)

# 5. PointPillars

- PointPillars의 구성
  - Feature Encoder (Pillar feature net)
  - From Pillars to a dense tensor (Stacked Pillars) 
  - From Stacked Pillars to Learned Features
  - Generating the Pseudo Image from Learned features
- Backbone
- Detection Head (SSD)

**[Comments]**
- 정확도가 굉장히 높고 가장 빠른 모델 중 하나라는 점에서 기억해두어야 할 것.

**[Reference]**

참고 논문: [PointPillars: Fast Encoders for Object Detection from Point Clouds](https://arxiv.org/pdf/1812.05784.pdf)

참고 기사: [PointPillars — 3D Point Clouds Bounding Box Detection and Tracking (PointNet, PointNet++, LaserNet, Point Pillars and Complex Yolo) — Series 5 (Part 5)](https://becominghuman.ai/pointpillars-3d-point-clouds-bounding-box-detection-and-tracking-pointnet-pointnet-lasernet-67e26116de5a)

---
# 6. Epilogue

> 기존의 방식들을 활용하여 보다 나은 기술이 생겨난다.

이번 스터디를 통해 기존의 기술을 활용하고, 또 그렇게 생겨난 기술을 활용하여 단점을 보완한 보다 나은 기술이 만들어지는 등 과정을 보게 된 것 같다.

프로젝트 시작에 앞서 기초적인 배경지식을 쌓을 수 있어서 좋은 시간이었다.

프로젝트를 잘 완성하도록 기존 기술에서 우리가 필요한 기술들을 잘 찾아 융합하도록 이제는 하나씩 직접 구현해보기 시작해야겠다.

