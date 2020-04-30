
## Filtrar datasets
En aquest punt explicarem com filtrar el dataset que tenim amb tota la informació dels alquilers.

El primer que hem de fer es crear una vista amb els valors que anem a filtrar.

`<form action="show" method="post">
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

`public function getSearch(){
        $barris = DB::table('alquilers')->groupBy('nom_barri')->get('nom_barri');
        $anys = DB::table('alquilers')->groupBy('any')->get('any');
        return view('catalog.search', array('barris'=>$barris), array('anys'=>$anys));
    }`

Hem de recordar fer el import de DB al nostre controlador
`use Illuminate\Support\Facades\DB;`