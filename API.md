
## Filtrar datasets
En aquest punt explicarem com filtrar el dataset que tenim amb tota la informació dels alquilers.

El primer que hem de fer es crear una vista amb els valors que anem a filtrar.

> `<form action="show" method="post">
        {{ csrf_field() }}
        {{method_field('POST')}}
            <select class="" name="selectBarri" id="selectBarri">
                @foreach($barris as $key => $barri)
                    <option>{{ $barri->nom_barri }}</option>
                @endforeach
            </select>
            <select class="" name="selectAny" id="selectAny">
                @foreach($anys as $key => $any)
                    <option>{{ $any->any }}</option>
                @endforeach
            </select>
            <input type="submit" id="env" value="Buscar">
        </form>`

Un cop creada la vista al controlador haurem de passar les dades necessaries.

> `public function getSearch(){
        $barris = DB::table('alquilers')->groupBy('nom_barri')->get('nom_barri');
        $anys = DB::table('alquilers')->groupBy('any')->get('any');
        return view('catalog.search', array('barris'=>$barris), array('anys'=>$anys));
    }`

Hem de recordar fer el import de DB al nostre controlador.

> `use Illuminate\Support\Facades\DB;`

Un cop fet tots els passos anteriors ja podem veure la vista correctament.
![La vista que hem creat del filtre](https://i.ibb.co/c3c4sqq/Screenshot-1.png)

Ara crearem la vista per a les dades filtrades, per a aixó posarem una taula com aquesta.


<table class="table text-center">
<tr>
    <th>Any</th>
    <th>Trimestre</th>
    <th>Codi Districte</th>
    <th>Nom Districte</th>
    <th>Codi Barri</th>
    <th>Nom Barri</th>
    <th>Lloguer Mitjà</th>
    <th>Preu</th>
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
</tr>
</table>


Al controlador també haurem de posar les dades que estan entrant.

> `public function postShow(){
        $any = Request::input('selectAny');
        $barri = Request::input('selectBarri');
        $anyQuery = DB::table('alquilers')->where('nom_barri', $barri)->where('any', $any)->get();
        return view('catalog.show', array('alquilers' => $anyQuery));
    }`

Aquí haurem de fer una altre import.

> `use Request;`

Això farà que poguem saber les dades que se'ns han enviat desde la pagina del filtre.
Al fitxer routes també s'hauràn d'afegir les noves rutes per les vistes.

> `Route::get('/catalog/search', 'CatalogController@getSearch');

Route::get('/catalog/create', 'CatalogController@getCreate');`

Ja tindrem la vista filtrada
![Així quedaría la taula filtrada](https://i.ibb.co/JxN2Ywt/Screenshot-2.png)
