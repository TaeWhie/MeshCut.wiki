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

    internal static void SortVertices(List<Vector3> _target, out List<Vector3> _result)//새로 생긴 정점들이 겹치는 경우가 있기 때문에 이를 제거하고 순서를 정한다.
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
    }
문제2. 폴리곤 그리기
============================
이제 폴리곤을 그려야 하는데, submesh를 이용하여 그려낼 것이다.  
여기서 중요한 점은 기존에 있는 값에 추가를 해줘야 한다는 점이다.  
그래야 outside와 inside를 모두 그려 낼 수 있다.  
그려내는 순서를 정하는 것이 중요한데, 그 순서를 맞춰주는 함수가 MakeCap이다.  
MakeCap은 앞에서 구한 정점들을 바탕으로 그것의 중점을 구해 연결하여 그릴 순서를 정해주는 함수이다.

    internal static void MakeCap(Vector3 _faceNormal, List<Vector3> _relatedVerts,
        out List<Vector3> _aSideVerts, out List<Vector3> _bSideVerts,
        out List<Vector3> _aSideNors, out List<Vector3> _bSideNors,
        out List<Vector2> _aSideUvs, out List<Vector2> _bSideUvs,
        out List<int> _aSideTris, out List<int> _bSideTris)//중앙에 정점을 구한뒤 그 정점과 나머지 정정들을 이어서 폴리곤을 형성한다.
    {
        _aSideVerts = new List<Vector3>();
        _bSideVerts = new List<Vector3>();
        _aSideNors = new List<Vector3>();
        _bSideNors = new List<Vector3>();
        _aSideUvs = new List<Vector2>();
        _bSideUvs = new List<Vector2>();
        _aSideTris = new List<int>();
        _bSideTris = new List<int>();
        _aSideVerts.AddRange(_relatedVerts);
        _bSideVerts.AddRange(_relatedVerts);
        if (_relatedVerts.Count < 2) return;

        //Calculate center of the cap
        Vector3 center = Vector3.zero;
        foreach (Vector3 v in _relatedVerts)
        {
            center += v;
        }
        center /= _relatedVerts.Count;
        //Add center vert to both side at last
        _aSideVerts.Add(center);
        _bSideVerts.Add(center);

        //Calculate cap data
        //Normal
        for (int i = 0; i < _aSideVerts.Count; i++)
        {
            _aSideNors.Add(_faceNormal);
            _bSideNors.Add(-_faceNormal);
        }
        //Uv
        //Basis on sliced plane
        Vector3 forward = Vector3.zero;
        forward.x = _faceNormal.y;
        forward.y = -_faceNormal.x;
        forward.z = _faceNormal.z;
        Vector3 left = Vector3.Cross(forward, _faceNormal);
        for (int i = 0; i < _relatedVerts.Count; i++)
        {
            Vector3 dir = _relatedVerts[i] - center;
            Vector2 relatedUV = Vector2.zero;
            relatedUV.x = 0.5f + Vector3.Dot(dir, left);
            relatedUV.y = 0.5f + Vector3.Dot(dir, forward);
            _aSideUvs.Add(relatedUV);
            _bSideUvs.Add(relatedUV);
        }
        _aSideUvs.Add(new Vector2(0.5f, 0.5f));
        _bSideUvs.Add(new Vector2(0.5f, 0.5f));
        //Triangle
        int centerIdx = _aSideVerts.Count - 1;
        //Check first triangle face where
        float faceDir = Vector3.Dot(_faceNormal, Vector3.Cross(_relatedVerts[0] - center, _relatedVerts[1] - _relatedVerts[0]));
        //Store tris
        for (int i = 0; i < _aSideVerts.Count - 1; i++)
        {
            int idx0 = i;
            int idx1 = (i + 1) % (_aSideVerts.Count - 1);
            if (faceDir < 0)
            {
                _aSideTris.Add(centerIdx);
                _aSideTris.Add(idx1);
                _aSideTris.Add(idx0);

                _bSideTris.Add(centerIdx);
                _bSideTris.Add(idx0);
                _bSideTris.Add(idx1);
            }
            else
            {
                _aSideTris.Add(centerIdx);
                _aSideTris.Add(idx0);
                _aSideTris.Add(idx1);

                _bSideTris.Add(centerIdx);
                _bSideTris.Add(idx1);
                _bSideTris.Add(idx0);
            }
        }
    }
MakeCap을 이용하여 순서를 지정했다면, 그것을 기존의 정점리스트와 합치는 작업이 필요하다.  
그릴 정점들을 addRange를 통해 뒤로 미뤄 넣고, CapTris의 값들을 기존 Tris의 수 만큼 더 하면 된다.  

    MakeCap(_sliceNormal, sortedCreatedVerts, out aSideCapVerts, out bSideCapVerts, out aSideCapNors, out bSideCapNors, out aSideCapUvs, out bSideCapUvs, out aSideCapTris, out bSideCapTris);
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
        }
마지막으로 submesh를 이용하여 그려주면 된다.  

       //세팅된 값들을 통해 Aside와 Bside를 그리는 과정
        Mesh aMesh = new Mesh();
        Mesh bMesh = new Mesh();
        aMesh.vertices = aSideVerts.ToArray();
        aMesh.normals = aSideNors.ToArray();
        aMesh.uv = aSideUvs.ToArray();
        aMesh.subMeshCount = _target.GetComponent<MeshRenderer>().sharedMaterials.Length + 1; //Sub mesh의 개수를 하나 늘린다.
        aMesh.SetTriangles(aSideTris, 0);
        aMesh.SetTriangles(aSideCapTris, _target.GetComponent<MeshRenderer>().sharedMaterials.Length); //Sub mesh에 단면을 넣는다.
        bMesh.vertices = bSideVerts.ToArray();
        bMesh.normals = bSideNors.ToArray();
        bMesh.uv = bSideUvs.ToArray();
        bMesh.subMeshCount = _target.GetComponent<MeshRenderer>().sharedMaterials.Length + 1; //Sub mesh의 개수를 하나 늘린다.
        bMesh.SetTriangles(bSideTris, 0);
        bMesh.SetTriangles(bSideCapTris, _target.GetComponent<MeshRenderer>().sharedMaterials.Length); //Sub mesh에 단면을 넣는다.

        GameObject aObject = new GameObject(_target.name + "_A", typeof(MeshFilter), typeof(MeshRenderer));
        GameObject bObject = new GameObject(_target.name + "_B", typeof(MeshFilter), typeof(MeshRenderer));
        Material[] mats = new Material[_target.GetComponent<MeshRenderer>().sharedMaterials.Length + 1];
        for (int i = 0; i < _target.GetComponent<MeshRenderer>().sharedMaterials.Length; i++)
        {
            mats[i] = _target.GetComponent<MeshRenderer>().sharedMaterials[i];
        }
        mats[_target.GetComponent<MeshRenderer>().sharedMaterials.Length] = _ineterial; //마지막에 단면에 쓰일 material을 적용
        aObject.GetComponent<MeshFilter>().sharedMesh = aMesh;
        aObject.GetComponent<MeshRenderer>().sharedMaterials = mats;
        bObject.GetComponent<MeshFilter>().sharedMesh = bMesh;
        bObject.GetComponent<MeshRenderer>().sharedMaterials = mats;
        aObject.transform.position = _target.transform.position;
        aObject.transform.rotation = _target.transform.rotation;
        aObject.transform.localScale = _target.transform.localScale;
        bObject.transform.position = _target.transform.position;
        bObject.transform.rotation = _target.transform.rotation;
        bObject.transform.localScale = _target.transform.localScale;

        _target.SetActive(false);//기존에 있던 Cube를 비활성화

        return new GameObject[] { aObject, bObject };//잘린 오브젝트들 반환

이 과정을 모두 거치면 속이 채워진 MeshCut을 할 수 있다.  
![inside](https://user-images.githubusercontent.com/101923824/160546396-40d815ef-496b-4a42-b11c-8de74e654d2e.PNG)

