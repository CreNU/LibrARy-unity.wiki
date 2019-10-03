Welcome to the librARy-unity wiki!

# TargetObj.cs
## 상수 (constants)
- **float BlockHeight**

책장 한 칸의 **아래 프레임 윗면**부터 **위 프레임 아랫면**까지의 길이입니다.

= (책을 꽂을 수 있는 공간의 높이 + 바닥 프레임의 두께)

계산의 편의를 위해 프레임 두께를 포함합니다.

<br>

- **float BlockWidth**

책장 한 칸의 **왼쪽 프레임 오른쪽면**부터 **오른쪽 프레임 오른쪽면**까지의 길이입니다.

= (책을 꽂을 수 있는 공간의 가로 길이 + 옆면 프레임의 두께)

계산의 편의를 위해 프레임 두께를 포함합니다.

<br>

- **float BlockDepth**

책장 두께의 1/4 값입니다.

책장 양 옆에 책을 꽂을 수 있으며, 책장 두께의 가운데 점을 기준점으로 잡고 있기때문에

이 값을 빼거나 더해 양 옆의 칸을 나타낼 수 있습니다.

<br>

- **float Pivotx**
- **float Pivoty**
- **float Pivotz**

<br>

- **int Left**

책장의 왼쪽을 나타냅니다. 1 값을 갖습니다.

<br>

- **int Right**

책장의 왼쪽을 나타냅니다. 2 값을 갖습니다.

<br>


