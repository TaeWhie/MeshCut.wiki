MeshCut의 과정  
==========================
1. 오브젝트의 메쉬를 자를 단면 기준으로 둘로 나눈다.  
2. 나눠진 두 메쉬로 새로운 메쉬를 생성한다.
3. 잘려진 단면을 서브 메쉬로 만들어 채운다.  

OutSideCut의 기본 원리  
============================
![](https://postfiles.pstatic.net/MjAyMTAxMjlfNjcg/MDAxNjExODgxMzU3MTU3.f22_GZUN29n_S1eJONF0Ex1wuH778BK27RVmv8LgkMcg.CzAL56y-HyuIk-h4DqQp6f8Zlna9rc0n8BkvQalaQjIg.PNG.shol9570/image.png?type=w966)  
정육면체를 위에서 봤을떄, 위 같은 면에 메쉬 커팅을 한다고 생각해 봅시다.  
* 빨간색 선은 자를 단면  
* 파란색 화살표는 단면의 노말 벡터  
  
![](https://postfiles.pstatic.net/MjAyMTAxMjlfMjAx/MDAxNjExODgxNTMyNjQ1._-KKLzh5Oeu1bmlTsMNCVVeGe2qPyAcCbSa5fG00xkcg.FDuqqHfgtJXeWIUT16FMszgYbco8oGhsIvmtZ19Qz98g.PNG.shol9570/image.png?type=w966)  
단면의 노말 벡터와 각 정점들을 내적하게 되면 두 가지로 나눌 수 있다.  
여기서 내적을 하는 이유는 단면이 바라보는 기준으로 앞에 있느냐 뒤에 있느냐를 나누기 위해서이다.  
그렇게 내적을 하고 나면, 각 정점이 양수 인가 음수인가로 나눌수 있다.  
그리고 이것으로 Aside와 Bside를 구분 할 것이다.  
이를 활용한 코드는 다음과 같다.
<pre><code>  //단면의 노멀벡터와 정점부터 잘려지는 곳까지의 벡터를 내적한다.
            float dot0 = Vector3.Dot(_sliceNormal, vert0 - _slicePoint);
            float dot1 = Vector3.Dot(_sliceNormal, vert1 - _slicePoint);
            float dot2 = Vector3.Dot(_sliceNormal, vert2 - _slicePoint);
            //이 과정을 통해 각 정점들이 면의 앞에 있는지 뒤에 있는지를 알수 있다.
            if (dot0 < 0 && dot1 < 0 && dot2 < 0)//모든 점들이 뒤에 있을 떄
            {
                aSideVerts.Add(vert0);
                aSideVerts.Add(vert1);
                aSideVerts.Add(vert2);
                aSideNors.Add(nor0);
                aSideNors.Add(nor1);
                aSideNors.Add(nor2);
                aSideUvs.Add(uv0);
                aSideUvs.Add(uv1);
                aSideUvs.Add(uv2);
                aSideTris.Add(aSideTris.Count);
                aSideTris.Add(aSideTris.Count);
                aSideTris.Add(aSideTris.Count);
            }
            else if (dot0 >= 0 && dot1 >= 0 && dot2 >= 0)//모든 점들이 앞에 있을때
            {
                bSideVerts.Add(vert0);
                bSideVerts.Add(vert1);
                bSideVerts.Add(vert2);
                bSideNors.Add(nor0);
                bSideNors.Add(nor1);
                bSideNors.Add(nor2);
                bSideUvs.Add(uv0);
                bSideUvs.Add(uv1);
                bSideUvs.Add(uv2);
                bSideTris.Add(bSideTris.Count);
                bSideTris.Add(bSideTris.Count);
                bSideTris.Add(bSideTris.Count);
            }//여기까지 기존에 있던 정점들을 내적을 통하여 Aside와 Bside로 나누는 작업(여기에 포함된 폴리곤은 잘리지 않는다!)</code></pre>  
위 코드에서도 보았듯이, 오브젝트에 존재하는 정점만을 구분해서는 잘려진 면을 구현할 수 없다.  
절단된 폴리곤을 만들기 위하여 어떤 과정을 거쳐야만 한다.  
![](https://postfiles.pstatic.net/MjAyMTAxMjlfMTIy/MDAxNjExODgxODAzMDQ4.yd-HcerRAYUBlNZ0yHBXdnv-yhW23UdoAWMjBqgBZJwg.ZbDCH7FGTxkQULYxaFbyv-mcTlH-DhScYOKpdqMuJO0g.PNG.shol9570/image.png?type=w966)  
위 면만 놓고 봤을떄, 2개의 폴리곤으로 이루어진 면임을 알 수 있다.  
그림에서 보듯이 우리는 2개의 폴리곤을 4개의 폴리곤으로 만들어야한다.  
폴리곤을 만들기 위해서는 정점의 위치를 알아야하는데...  
![](https://postfiles.pstatic.net/MjAyMTAxMjlfMjgw/MDAxNjExODg5NjAzMzA3.vodg1r5xnVgTvaltEZKgNTFLnQiB8TPkO5G-CFuZSq4g.Y_IpZZgGrIp-b7jq6s50mF9xixIGJ5vlboFXsWOE-ygg.PNG.shol9570/image.png?type=w966)  
이 절단면을 따라 3개의 교차점이 새로 생기는 정점이라는 것을 알 수 있다.  
그리고 이 점들을 알아 내면 폴리곤을 그리는 것은 어렵지 않다.  
![](https://postfiles.pstatic.net/MjAyMTAxMjlfMTI5/MDAxNjExODg5ODIwMTkw.6DKm_H_LpmIwpxAJYMB9nJMWGe_k-nIu4N7zcLZHEqUg.Vt3sjTIjuykVeEf2kke14eTHWon_VeCgGQOaXrFcixIg.PNG.shol9570/image.png?type=w966)  
(v1,v2) 선분을 놓고 봤을때 v1에서 단면까지의 거리와 v2에서 단면까지의 거리 비율과,
v1에서 교차점p까지의 거리와 v2에서 교차점p까지의 거리 비율이 일치하다는걸 알 수 있다.  
두 정점 v1, v2에서 단면까지의 거리는 어떻게 알 수 있을까?  
내적을 이용하면 된다.  
![](https://postfiles.pstatic.net/MjAyMTAxMjlfMjc4/MDAxNjExODkwNjM5NjY5.UL2Vgck9KP-WKnNkNW71teQXASEOeqifSs38cqWOl94g.RVy8iUpR_on5eWvZKCysWjoleN9wlxS8sqDiCvovw3og.PNG.shol9570/image.png?type=w966)  
저희는 단면 위의 임의의 점 o를 알고 있다.  
그렇기에 o에서 v1으로 향하는 벡터를 알 수 있다.  
그리고 저희는 단면이 향하는 방향을 알고 있다.  
![캡처](https://user-images.githubusercontent.com/101923824/160228146-957cb161-4579-4a63-8589-0216338ed0a3.PNG)  
위와 같은 공식에 따르면 o에서 v1으로 가는 벡터와 단면이 바라보는 방향의 벡터를 내적하면  
선분 (r, v1)의 길이를 알 수 있다.  
이 공식에 따라서 v1과 v2가 각각 단면에서 얼마나 떨어져 있는지를 알 수 있다.  
그러면 이제 v1과 v2 사이의 새로운 정점 위치는  
v1에서 v2로 향하는 방향의 벡터에 v1이 차지하는 비율만큼을 곱해주면 정확한 위치가 나온다.    

이를 활용한 코드는 다음과 같다.  
<pre><code>
            else//조금이라도 절단 면에 걸린다면 이 과정을 거친다. 폴리곤을 자르는 과정이다.
            {
                //같이 있는 두 정점과, 혼자 있는 한 정점의 정보를 준비한다.
                //Mathf.Sign => 양수이거나 0이면 1을 반환하고, 음수이면 -1을 반환합니다.
                //삼항 연산자 => ?기준 앞의 전제에 따라 true : false 
                int aloneVertIdx = Mathf.Sign(dot0) == Mathf.Sign(dot1) ? vertIdx2 : (Mathf.Sign(dot0) == Mathf.Sign(dot2) ? vertIdx1 : vertIdx0);
                int otherVertIdx0 = Mathf.Sign(dot0) == Mathf.Sign(dot1) ? vertIdx0 : (Mathf.Sign(dot0) == Mathf.Sign(dot2) ? vertIdx2 : vertIdx1);
                int otherVertIdx1 = Mathf.Sign(dot0) == Mathf.Sign(dot1) ? vertIdx1 : (Mathf.Sign(dot0) == Mathf.Sign(dot2) ? vertIdx0 : vertIdx2);
                //폴리곤을 어떤 식으로 자르든 한개의 정점만이 따로 있다.
                Vector3 aloneVert = orinVerts[aloneVertIdx];
                Vector3 otherVert0 = orinVerts[otherVertIdx0];
                Vector3 otherVert1 = orinVerts[otherVertIdx1];
                Vector3 aloneNor = orinNors[aloneVertIdx];
                Vector3 otherNor0 = orinNors[otherVertIdx0];
                Vector3 otherNor1 = orinNors[otherVertIdx1];
                Vector2 aloneUv = orinUvs[aloneVertIdx];
                Vector2 otherUv0 = orinUvs[otherVertIdx0];
                Vector2 otherUv1 = orinUvs[otherVertIdx1];

                float alone2PlaneDist = Mathf.Abs(Vector3.Dot(_sliceNormal, aloneVert - _slicePoint));
                float other02PlaneDist = Mathf.Abs(Vector3.Dot(_sliceNormal, otherVert0 - _slicePoint));
                float other12PlaneDist = Mathf.Abs(Vector3.Dot(_sliceNormal, otherVert1 - _slicePoint));
                float alone2Other0Ratio = alone2PlaneDist / (alone2PlaneDist + other02PlaneDist);
                float alone2Other1Ratio = alone2PlaneDist / (alone2PlaneDist + other12PlaneDist);
                //혼자있는 정점과 다른 한점의 내적 비율을 이용하여, 선형보간을 통해 단면위에 올라가 있는 점을 구한다.

                //Vector3.Learp(선형보간) t = 0일때 t을 반환합니다. t = 1 일때 to 를 반환합니다. t = 0.5 일때 from 과 to 사이의 중간 지점을 반환합니다.
                Vector3 createdVert0 = Vector3.Lerp(aloneVert, otherVert0, alone2Other0Ratio);
                Vector3 createdVert1 = Vector3.Lerp(aloneVert, otherVert1, alone2Other1Ratio);
                Vector3 createdNor0 = Vector3.Lerp(aloneNor, otherNor0, alone2Other0Ratio);
                Vector3 createdNor1 = Vector3.Lerp(aloneNor, otherNor1, alone2Other1Ratio);
                Vector2 createdUv0 = Vector2.Lerp(aloneUv, otherUv0, alone2Other0Ratio);
                Vector2 createdUv1 = Vector2.Lerp(aloneUv, otherUv1, alone2Other1Ratio);
                createdVerts.Add(createdVert0);
                createdVerts.Add(createdVert1);
                createdNors.Add(createdNor0);
                createdNors.Add(createdNor1);
                createdUvs.Add(createdUv0);
                createdUvs.Add(createdUv1);

                //혼자 다른 방향에 있는 정점의 위치에 따라 다르게 넣어준다.
                float aloneSide = Vector3.Dot(_sliceNormal, aloneVert - _slicePoint);
                if (aloneSide < 0)
                {
                    //A side
                    aSideVerts.Add(aloneVert);
                    aSideVerts.Add(createdVert0);
                    aSideVerts.Add(createdVert1);
                    aSideNors.Add(aloneNor);
                    aSideNors.Add(createdNor0);
                    aSideNors.Add(createdNor1);
                    aSideUvs.Add(aloneUv);
                    aSideUvs.Add(createdUv0);
                    aSideUvs.Add(createdUv1);
                    aSideTris.Add(aSideTris.Count);
                    aSideTris.Add(aSideTris.Count);
                    aSideTris.Add(aSideTris.Count);

                    //B side
                    bSideVerts.Add(otherVert0);
                    bSideVerts.Add(otherVert1);
                    bSideVerts.Add(createdVert0);
                    bSideNors.Add(otherNor0);
                    bSideNors.Add(otherNor1);
                    bSideNors.Add(createdNor0);
                    bSideUvs.Add(otherUv0);
                    bSideUvs.Add(otherUv1);
                    bSideUvs.Add(createdUv0);
                    bSideTris.Add(bSideTris.Count);
                    bSideTris.Add(bSideTris.Count);
                    bSideTris.Add(bSideTris.Count);

                    bSideVerts.Add(otherVert1);
                    bSideVerts.Add(createdVert1);
                    bSideVerts.Add(createdVert0);
                    bSideNors.Add(otherNor1);
                    bSideNors.Add(createdNor1);
                    bSideNors.Add(createdNor0);
                    bSideUvs.Add(otherUv1);
                    bSideUvs.Add(createdUv1);
                    bSideUvs.Add(createdUv0);
                    bSideTris.Add(bSideTris.Count);
                    bSideTris.Add(bSideTris.Count);
                    bSideTris.Add(bSideTris.Count);
                }
                else
                {
                    //B side
                    bSideVerts.Add(aloneVert);
                    bSideVerts.Add(createdVert0);
                    bSideVerts.Add(createdVert1);
                    bSideNors.Add(aloneNor);
                    bSideNors.Add(createdNor0);
                    bSideNors.Add(createdNor1);
                    bSideUvs.Add(aloneUv);
                    bSideUvs.Add(createdUv0);
                    bSideUvs.Add(createdUv1);
                    bSideTris.Add(bSideTris.Count);
                    bSideTris.Add(bSideTris.Count);
                    bSideTris.Add(bSideTris.Count);

                    //A side
                    aSideVerts.Add(otherVert0);
                    aSideVerts.Add(otherVert1);
                    aSideVerts.Add(createdVert0);
                    aSideNors.Add(otherNor0);
                    aSideNors.Add(otherNor1);
                    aSideNors.Add(createdNor0);
                    aSideUvs.Add(otherUv0);
                    aSideUvs.Add(otherUv1);
                    aSideUvs.Add(createdUv0);
                    aSideTris.Add(aSideTris.Count);
                    aSideTris.Add(aSideTris.Count);
                    aSideTris.Add(aSideTris.Count);

                    aSideVerts.Add(otherVert1);
                    aSideVerts.Add(createdVert1);
                    aSideVerts.Add(createdVert0);
                    aSideNors.Add(otherNor1);
                    aSideNors.Add(createdNor1);
                    aSideNors.Add(createdNor0);
                    aSideUvs.Add(otherUv1);
                    aSideUvs.Add(createdUv1);
                    aSideUvs.Add(createdUv0);
                    aSideTris.Add(aSideTris.Count);
                    aSideTris.Add(aSideTris.Count);
                    aSideTris.Add(aSideTris.Count);
                }
            }</code></pre>  
마지막으로 나눠준 정점들을 Aside와 Bside 나눠서 그려주면 완성이다.
코드는 다음과 같다.  
<pre><code>//세팅된 값들을 통해 Aside와 Bside를 그리는 과정
        Mesh aMesh = new Mesh();
        Mesh bMesh = new Mesh();
        aMesh.vertices = aSideVerts.ToArray();
        aMesh.normals = aSideNors.ToArray();
        aMesh.uv = aSideUvs.ToArray();
        aMesh.SetTriangles(aSideTris, 0);
        bMesh.vertices = bSideVerts.ToArray();
        bMesh.normals = bSideNors.ToArray();
        bMesh.uv = bSideUvs.ToArray();
        bMesh.SetTriangles(bSideTris, 0);

        GameObject aObject = new GameObject(_target.name + "_A", typeof(MeshFilter), typeof(MeshRenderer));
        GameObject bObject = new GameObject(_target.name + "_B", typeof(MeshFilter), typeof(MeshRenderer));
        Material[] mats = _target.GetComponent<MeshRenderer>().sharedMaterials;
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

        return new GameObject[] { aObject, bObject };//잘린 오브젝트들 반환</code></pre>  
자르면 다음과 같은 결과를 얻을 수 있다.  
![outside](https://user-images.githubusercontent.com/101923824/160228497-28d5111e-9c21-4586-92d1-55bb1cba9ed2.PNG)  
이와 같이 내부가 텅빈 상태로 출력되는 것을 확인 할 수 있다.  



