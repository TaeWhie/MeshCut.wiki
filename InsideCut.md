InsideCut의 기본원리
========================
잘려진 단면의 내부를 채우는 과정이다.  
원리는 간단하다.  
1. 단면 위에 존재하는 모든 정점의 중간지점을 구한다.  
2. 그 점을 정점들과 이어서 submesh로 채운다.  
  
그림으로 표현하면 이렇다.  
![](https://postfiles.pstatic.net/MjAyMTAxMjlfNjQg/MDAxNjExODkzMzgyMzI2.Gs-mgCEOAcbXSwBIFT2W_3fqUWnK6JghqWdbRvePmnog.XQvnvqpw72dXWQM0hnVbaTscQJC9PLIalK0IgVZ_lFgg.PNG.shol9570/image.png?type=w966)  
원리는 간단하나 구현은 쉽지 않다.  
  
문제1.  
단면위에 존재하는 정점들을 어떻게 구할 것인가?  
문제2.  
정점을 구한후, 어떤 식으로 그려낼 것 인가?  
  
문제1. 단면위에 존재하는 정점들
==========================
단면 위에 존재하는 정점들은 새로 생성된 점들의 집합이다.  
우리는 이전 outside cut에서 만든 createdVerts를 이용하여 단면 위의 정점을 구할 것이다.  
하지만 여기서 문제가 생긴다.  
createdVerts는 폴리곤 마다 형성된 새로운 점을 모아 둔것이기 때문에, 겹치는 정점이 존재하기 때문이다.  
그래서 우리는 이 중복되는 정점들을 삭제해 줄 필요가있다.  
그 역할을 해주는 것이 바로 SortVertices 함수이다.  
 <pre><code>internal static void SortVertices(List<Vector3> _target, out List<Vector3> _result)//새로 생긴 정점들이 겹치는 경우가 있기 때문에 이를 제거하고 순서를 정한다.
                                                                                       //두개의 선을 비교하여 끝자락의 어떤 점이라도 겹친다면 그 선분을 잇는 형식으로 이루어진다. 이 과정에서 겹치는 점을 제거된다.
    {
        _result = new List<Vector3>();
        _result.Add(_target[0]);
        _result.Add(_target[1]);
        int vertSetCount = _target.Count / 2;
        for (int i = 0; i < vertSetCount - 1; i++)
        {
            Vector3 vert0 = _target[i * 2];
            Vector3 vert1 = _target[i * 2 + 1];
            for (int j = i + 1; j < vertSetCount; j++)
            {
                Vector3 cVert0 = _target[j * 2];
                Vector3 cVert1 = _target[j * 2 + 1];
                if (vert1 == cVert0)
                {
                    _result.Add(cVert1);

                    SwapTwoIndexSet<Vector3>(ref _target, i * 2 + 2, i * 2 + 3, j * 2, j * 2 + 1);
                }
                else if (vert1 == cVert1)
                {
                    _result.Add(cVert0);

                    SwapTwoIndexSet<Vector3>(ref _target, i * 2 + 2, i * 2 + 3, j * 2 + 1, j * 2);
                }
            }
        }
        if (_result[0] == _result[_result.Count - 1]) _result.RemoveAt(_result.Count - 1);
    }

    internal static void SwapTwoIndexSet<T>(ref List<T> _target, int _idx00, int _idx01, int _idx10, int _idx11)
    {
        T temp0 = _target[_idx00];
        T temp1 = _target[_idx01];
        _target[_idx00] = _target[_idx10];
        _target[_idx01] = _target[_idx11];
        _target[_idx10] = temp0;
        _target[_idx11] = temp1;
    }</code></pre>  
문제2. 폴리곤 그리기
============================
이제 폴리곤을 그려야 하는데, submesh를 이용하여 그려낼 것이다.  
여기서 중요한 점은 기존에 있는 값에 추가를 해줘야 한다는 점이다.  
그래야 outside와 inside를 모두 그려 낼 수 있다.  
그려내는 순서를 정하는 것이 중요한데, 그 순서를 맞춰주는 함수가 MakeCap이다.  
MakeCap은 앞에서 구한 정점들을 바탕으로 그것의 중점을 구해 연결하여 그릴 순서를 정해주는 함수이다.
<pre><code> MakeCap(_sliceNormal, sortedCreatedVerts, out aSideCapVerts, out bSideCapVerts, out aSideCapNors, out bSideCapNors, out aSideCapUvs, out bSideCapUvs, out aSideCapTris, out bSideCapTris);
        //기존의 List에 Cap의 값들을 붙혀준다.
        aSideVerts.AddRange(aSideCapVerts);
        aSideNors.AddRange(aSideCapNors);
        aSideUvs.AddRange(aSideCapUvs);
        for (int i = 0; i < aSideCapTris.Count; i++)
        {
            aSideCapTris[i] = aSideCapTris[i] + aSideTris.Count;//CapTris의 값이 시작값으로 되어있기 때문에,뒤에 기존 Tris의 수 만큼 뒤로 미뤄준다.
        }

        bSideVerts.AddRange(bSideCapVerts);
        bSideNors.AddRange(bSideCapNors);
        bSideUvs.AddRange(bSideCapUvs);
        for (int i = 0; i < bSideCapTris.Count; i++)
        {
            bSideCapTris[i] = bSideCapTris[i] + bSideTris.Count;
        }</code></pre>


