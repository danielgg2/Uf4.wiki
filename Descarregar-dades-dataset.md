En aquest punt el que farem es principalment afegir codi a l'anterior per a poder descarregar les dades que ens interesin del dataset que hem filtrat.
Per a aixó a la vista de les dades filtrades afegirem un camp a la taula per a que quedi tal que així
`<table class="table text-center">
<tr>
    <th>Any</th>
    <th>Trimestre</th>
    <th>Codi Districte</th>
    <th>Nom Districte</th>
    <th>Codi Barri</th>
    <th>Nom Barri</th>
    <th>Lloguer Mitjà</th>
    <th>Preu</th>
    <th>Fitxer descarrega<th>
</tr>
<tr>
    <td>{{$alquiler->any}}</td>
    <td>{{$alquiler->trimestre}}</td>
    <td>{{$alquiler->codi_districte}}</td>
    <td>{{$alquiler->nom_districte}}</td>
    <td>{{$alquiler->codi_barri}}</td>
    <td>{{$alquiler->nom_barri}}</td>
    <td>{{$alquiler->lloguer_mitja}}</td>
    <td>{{$alquiler->preu}}</td>
    <td style="display:none">{{file_put_contents('Json/'.$alquiler->id.'.json', json_encode($alquiler))}}</td>
            <td><a href="{{url('hola/'.$alquiler->id)}}" > Descargar Json</a></td>
</tr>
</table>`

Per a crear aquest link haurem de cridar a una funció però ocultant el contingut de la crida.

` <td style="display:none">{{file_put_contents('Json/'.$alquiler->id.'.json', json_encode($alquiler))}}</td>
            <td><a href="{{url('hola/'.$alquiler->id)}}" > Descargar Json</a></td>`

El codi d'aqueta funció el posarem al controlador de la vista.

`public function download_contract($id)
    {
        $file="json/".$id.'.json';
        return response()->download($file);
    }`

Haurem de crear una carpeta que es digui json a la carpeta public del nostre projecte de laravel ja que serà allà on guardarà el .json que posteriorment descarregarem.