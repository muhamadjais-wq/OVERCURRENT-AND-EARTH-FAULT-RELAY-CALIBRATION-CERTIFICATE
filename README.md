<!DOCTYPE html>
<html lang="ms">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sijil Kalibrasi Relay (Digital)</title>
    <style>
        :root {
            --border-color: #000;
            --header-bg: #e0e0e0;
            --input-bg: #f9f9f9;
        }

        body {
            font-family: 'Segoe UI', Arial, sans-serif;
            background: #555;
            padding: 20px;
            margin: 0;
        }

        .page-container {
            width: 210mm; /* A4 Width */
            min-height: 297mm; /* A4 Height */
            background: white;
            margin: 0 auto;
            padding: 15mm;
            box-sizing: border-box;
            box-shadow: 0 0 10px rgba(0,0,0,0.3);
            position: relative;
        }

        /* HEADER */
        h2 { text-align: center; text-transform: uppercase; margin: 0 0 15px 0; border-bottom: 2px solid black; padding-bottom: 5px; font-size: 16pt; }
        
        /* INPUT STYLES */
        input, select {
            border: none;
            background: var(--input-bg);
            width: 100%;
            padding: 3px;
            font-family: inherit;
            font-size: 10pt;
            color: #000;
            text-align: center;
        }
        input:focus { background: #e8f0fe; outline: none; }
        .text-left { text-align: left; padding-left: 5px; }

        /* TABLES */
        table { width: 100%; border-collapse: collapse; margin-bottom: 10px; font-size: 10pt; }
        th, td { border: 1px solid var(--border-color); padding: 4px; vertical-align: middle; }
        th { background-color: var(--header-bg); font-weight: bold; text-align: center; }
        
        .section-header {
            background-color: var(--header-bg);
            font-weight: bold;
            padding: 5px;
            border: 1px solid var(--border-color);
            border-bottom: none;
            font-size: 11pt;
        }

        /* SPECIFIC LAYOUTS */
        .info-table td:first-child { width: 120px; font-weight: bold; background: #f0f0f0; }
        
        .details-header { background: #ccc; font-weight: bold; text-align: center; }

        .calc-hint {
            font-size: 8pt; color: red; font-style: italic; display: block; margin-top: 2px;
        }

        /* REFERENCE BOX STYLES */
        .ref-container {
            width: 210mm;
            margin: 20px auto;
            background: #f0f8ff;
            border: 2px dashed #007bff;
            padding: 20px;
            box-sizing: border-box;
            border-radius: 8px;
        }
        .ref-title {
            text-align: center; color: #0056b3; border-bottom: 1px solid #ccc; padding-bottom: 10px; margin-top: 0;
        }
        .ref-grid {
            display: grid; grid-template-columns: 1fr 1fr; gap: 20px; font-size: 0.9rem;
        }
        .ref-box {
            background: white; padding: 15px; border: 1px solid #ddd; border-radius: 5px;
        }
        .ref-formula {
            color: #28a745; font-style: italic; display: block; margin: 5px 0; font-weight: bold;
        }

        /* BUTTONS */
        .btn-panel {
            position: fixed; top: 20px; right: 20px; display: flex; flex-direction: column; gap: 10px;
        }
        .btn {
            padding: 10px 20px; background: #28a745; color: white; border: none; cursor: pointer; font-weight: bold; border-radius: 5px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        }
        .btn-blue { background: #007bff; }
        .btn:hover { opacity: 0.9; }

        /* PRINT MEDIA QUERY */
        @media print {
            body { background: white; padding: 0; }
            .page-container { width: 100%; box-shadow: none; margin: 0; padding: 0; }
            .btn-panel, .calc-hint, .no-print, .ref-container { display: none !important; }
            input, select { background: transparent; }
            /* Ensure inputs show value */
            input[type="number"]::-webkit-inner-spin-button { -webkit-appearance: none; }
        }
    </style>
</head>
<body>

<!-- CONTROL PANEL -->
<div class="btn-panel no-print">
    <button class="btn" onclick="window.print()">🖨️ CETAK / PDF</button>
    <button class="btn btn-blue" onclick="autoFillDemo()">📝 ISI DATA DEMO</button>
    <div style="background:white; padding:10px; border-radius:5px; font-size:0.8rem; width: 200px;">
        <strong>Tips Pintar:</strong><br>
        Sistem akan mengira nilai "TOP" (Target Operation Time) di Bahagian B secara automatik jika anda mengisi "Relay Setting" dan "Injected Current".
    </div>
</div>

<!-- SIJIL UTAMA (A4) -->
<div class="page-container">
    <h2>OVERCURRENT AND EARTH FAULT RELAY CALIBRATION CERTIFICATE</h2>

    <!-- COMPANY INFO -->
    <table>
        <tr>
            <td style="width: 150px; font-weight:bold;">Company Name</td>
            <td><input type="text" class="text-left" placeholder="Nama Syarikat Anda..."></td>
        </tr>
        <tr>
            <td style="font-weight:bold;">Registration No</td>
            <td><input type="text" class="text-left" placeholder="No Pendaftaran..."></td>
        </tr>
        <tr>
            <td style="font-weight:bold;">Address</td>
            <td><input type="text" class="text-left" placeholder="Alamat..."></td>
        </tr>
    </table>

    <!-- CLIENT INFO -->
    <table>
        <tr>
            <td style="width: 150px; font-weight:bold;">Client</td>
            <td><input type="text" class="text-left" id="clientName"></td>
        </tr>
        <tr>
            <td style="font-weight:bold;">Installation</td>
            <td><input type="text" class="text-left" id="installLoc"></td>
        </tr>
        <tr>
            <td style="font-weight:bold;">Circuit</td>
            <td><input type="text" class="text-left" id="circuitRef"></td>
        </tr>
        <tr>
            <td style="font-weight:bold;">Reference No.</td>
            <td><input type="text" class="text-left" value="REF-2025-001"></td>
        </tr>
    </table>

    <!-- EQUIPMENT DETAILS -->
    <table>
        <tr class="details-header">
            <td width="30%">CT Details</td>
            <td width="35%">O/C Relay Details</td>
            <td width="35%">E/F Relay Details</td>
        </tr>
        <tr>
            <td>
                <table style="border:none; margin:0;">
                    <tr><td>Make</td><td><input type="text"></td></tr>
                    <tr><td>Ratio</td><td><input type="text" id="ct_ratio" placeholder="e.g 400/5"></td></tr>
                    <tr><td>Class</td><td><input type="text" value="10P10"></td></tr>
                    <tr><td>Burden</td><td><input type="text" value="15VA"></td></tr>
                </table>
            </td>
            <td style="vertical-align:top;">
                <table style="border:none; margin:0;">
                    <tr><td>Make</td><td><input type="text" id="oc_make"></td></tr>
                    <tr><td>Type/Model</td><td><input type="text" id="oc_model"></td></tr>
                    <tr><td>Curve</td>
                        <td>
                            <select id="oc_curve" onchange="recalcAll()">
                                <option value="NI">Standard Inverse (NI) 3s</option>
                                <option value="VI">Very Inverse</option>
                                <option value="EI">Extremely Inverse</option>
                                <option value="DT">Definite Time</option>
                            </select>
                        </td>
                    </tr>
                </table>
            </td>
            <td style="vertical-align:top;">
                <table style="border:none; margin:0;">
                    <tr><td>Make</td><td><input type="text" id="ef_make"></td></tr>
                    <tr><td>Type/Model</td><td><input type="text" id="ef_model"></td></tr>
                    <tr><td>Curve</td>
                        <td>
                            <select id="ef_curve" onchange="recalcAll()">
                                <option value="NI">Standard Inverse (NI) 3s</option>
                                <option value="VI">Very Inverse</option>
                                <option value="EI">Extremely Inverse</option>
                                <option value="DT">Definite Time</option>
                            </select>
                        </td>
                    </tr>
                </table>
            </td>
        </tr>
    </table>

    <!-- SETTINGS SUMMARY -->
    <table style="margin-top: 5px;">
        <tr style="background:#ccc; font-weight:bold;">
            <td rowspan="2" style="width:15%">RELAY SETTING</td>
            <td>O/C (A or %)</td>
            <td>TMS (Time)</td>
            <td rowspan="2" style="width:15%">TEST SETTING</td>
            <td>O/C (A)</td>
            <td>TMS (Time)</td>
        </tr>
        <tr>
            <!-- Relay Setting Inputs -->
            <td><input type="number" id="set_oc_ps" step="0.01" placeholder="PS % / A" oninput="recalcAll()"></td>
            <td><input type="number" id="set_oc_tms" step="0.01" placeholder="TMS" oninput="recalcAll()"></td>
            <!-- Test Setting (Usually Calculated) -->
            <td><input type="number" id="test_oc_current" step="0.01" placeholder="Auto" readonly style="background:#eee;"></td>
            <td><input type="number" id="test_oc_tms" step="0.01" placeholder="=" readonly style="background:#eee;"></td>
        </tr>
        <tr>
            <td style="font-weight:bold; background:#eee;">E/F</td>
            <td><input type="number" id="set_ef_ps" step="0.01" placeholder="PS % / A" oninput="recalcAll()"></td>
            <td><input type="number" id="set_ef_tms" step="0.01" placeholder="TMS" oninput="recalcAll()"></td>
            <td style="font-weight:bold; background:#eee;">E/F</td>
            <td><input type="number" id="test_ef_current" step="0.01" placeholder="Auto" readonly style="background:#eee;"></td>
            <td><input type="number" id="test_ef_tms" step="0.01" placeholder="=" readonly style="background:#eee;"></td>
        </tr>
    </table>

    <!-- A) OPERATING CURRENT TEST -->
    <div class="section-header">A ) OPERATING CURRENT TEST (PICKUP TEST)</div>
    <table>
        <tr style="background:#ccc;">
            <th colspan="4">Overcurrent Relay</th>
            <th colspan="2">Earth Fault Relay</th>
        </tr>
        <tr style="font-weight:bold; background:#eee;">
            <td rowspan="2" width="15%">Setting<br>Current (A)</td>
            <td colspan="3">Operating Values (A) (Pickup)</td>
            <td width="20%">Setting<br>Current (A)</td>
            <td width="20%">Operation<br>(A)</td>
        </tr>
        <tr style="font-weight:bold; background:#eee;">
            <td>Phase R</td>
            <td>Phase Y</td>
            <td>Phase B</td>
            <td>(Io)</td>
            <td>(Pickup)</td>
        </tr>
        <tr>
            <td><input type="text" id="disp_oc_set" readonly></td>
            <td><input type="number" step="0.01"></td>
            <td><input type="number" step="0.01"></td>
            <td><input type="number" step="0.01"></td>
            <td><input type="text" id="disp_ef_set" readonly></td>
            <td><input type="number" step="0.01"></td>
        </tr>
    </table>

    <!-- B) OPERATING TIME TEST -->
    <div class="section-header">B ) OPERATING TIME TEST</div>
    <table>
        <tr style="background:#ccc;">
            <th colspan="4">Overcurrent Relay</th>
            <th colspan="2">Earth Fault Relay</th>
        </tr>
        <tr style="font-weight:bold; background:#eee;">
            <td width="20%">Injected<br>Current (A)</td>
            <td colspan="3">Operating Time (sec)</td>
            <td width="20%">Injected<br>Current (A)</td>
            <td width="20%">Operating<br>Time (sec)</td>
        </tr>
        <tr style="font-weight:bold; background:#eee;">
            <td><input type="number" id="inj_oc" placeholder="Inject..." oninput="recalcAll()" style="font-weight:bold;"></td>
            <td>Phase R</td>
            <td>Phase Y</td>
            <td>Phase B</td>
            <td><input type="number" id="inj_ef" placeholder="Inject..." oninput="recalcAll()" style="font-weight:bold;"></td>
            <td>(Time)</td>
        </tr>
        <tr>
            <td style="background:#eee; font-weight:bold;">TOP (Target)</td>
            <td colspan="3"><input type="text" id="calc_oc_time" readonly style="font-weight:bold; color:blue;"></td>
            <td style="background:#eee; font-weight:bold;">TOP (Target)</td>
            <td><input type="text" id="calc_ef_time" readonly style="font-weight:bold; color:blue;"></td>
        </tr>
        <tr>
            <td style="background:#eee; font-weight:bold;">Measured</td>
            <td><input type="number" step="0.01"></td>
            <td><input type="number" step="0.01"></td>
            <td><input type="number" step="0.01"></td>
            <td style="background:#eee; font-weight:bold;">Measured</td>
            <td><input type="number" step="0.01"></td>
        </tr>
    </table>

    <!-- C) STABILITY TEST -->
    <div class="section-header">C ) STABILITY TEST</div>
    <table>
        <tr style="background:#ccc;">
            <th width="25%">Phase Test</th>
            <th width="25%">Primary (A)</th>
            <th width="25%">Secondary (A)</th>
            <th width="25%">Residual Current (A)</th>
        </tr>
        <tr>
            <td>R - N</td>
            <td><input type="text"></td>
            <td><input type="text"></td>
            <td><input type="text"></td>
        </tr>
        <tr>
            <td>Y - N</td>
            <td><input type="text"></td>
            <td><input type="text"></td>
            <td><input type="text"></td>
        </tr>
        <tr>
            <td>B - N</td>
            <td><input type="text"></td>
            <td><input type="text"></td>
            <td><input type="text"></td>
        </tr>
    </table>

    <!-- TRIP TEST & REMARKS -->
    <table style="margin-top:10px;">
        <tr>
            <td width="25%" style="font-weight:bold;">Trip Voltage</td>
            <td><input type="text" value="30V DC"></td>
            <td width="25%" style="font-weight:bold;">Tripping Test</td>
            <td><input type="text" value="Functional"></td>
        </tr>
    </table>

    <div style="margin-top: 10px; border: 1px solid black; height: 60px; padding: 5px;">
        <strong>REMARKS:</strong>
        <textarea style="width:100%; height:40px; border:none; resize:none; font-family:inherit;" placeholder="Relay dalam keadaan baik..."></textarea>
    </div>

    <!-- SIGNATURE -->
    <div style="margin-top: 20px; font-size: 0.9rem;">
        I, being the competent person responsible for the testing and calibration of the above installation, hereby CERTIFY that the above installation has been tested and calibrated.
        <br><br><br>
        <div style="display:flex; justify-content:space-between; margin-top:30px;">
            <div style="text-align:center; width:40%; border-top:1px solid black;">
                Tested By (Competent Person)
            </div>
            <div style="text-align:center; width:40%; border-top:1px solid black;">
                Witnessed By (Client)
            </div>
        </div>
    </div>
</div>

<!-- BAHAGIAN TUTORIAL / RUJUKAN PENGIRAAN (Tidak Dicetak) -->
<div class="ref-container no-print">
    <h3 class="ref-title">📚 PANDUAN & CONTOH PENGIRAAN (RUJUKAN PANTAS)</h3>
    
    <div class="ref-grid">
        <!-- Box 1: Kiraan Injection -->
        <div class="ref-box">
            <strong>1. Penukaran Arus Primer ke Sekunder (Injection)</strong><br>
            <small>Untuk mengetahui berapa Ampere perlu disuntik berdasarkan kerosakan sebenar.</small><br>
            <span class="ref-formula">Arus Suntik = Arus Primer × (CT Sek / CT Prim)</span>
            <br>
            <strong>Contoh:</strong> Kerosakan 5000A, CT 400/5A.<br>
            Inject = 5000 × (5 / 400) = <strong>62.5 A</strong>
        </div>

        <!-- Box 2: Kiraan Setting -->
        <div class="ref-box">
            <strong>2. Kiraan Arus Setting (PS)</strong><br>
            <small>Menukar nilai % kepada Ampere sebenar relay.</small><br>
            <span class="ref-formula">I_set = (PS % ÷ 100) × I_CT(sekunder)</span>
            <br>
            <strong>Contoh:</strong> PS = 125%, CT Sek = 5A.<br>
            I_set = 1.25 × 5 = <strong>6.25 A</strong>
        </div>

        <!-- Box 3: Kiraan PSM -->
        <div class="ref-box">
            <strong>3. Plug Setting Multiplier (PSM)</strong><br>
            <small>Nisbah arus kerosakan berbanding arus setting.</small><br>
            <span class="ref-formula">PSM = Arus Suntik ÷ Arus Setting</span>
            <br>
            <strong>Contoh:</strong> Suntik 62.5A, Setting 6.25A.<br>
            PSM = 62.5 ÷ 6.25 = <strong>10</strong>
        </div>

        <!-- Box 4: Kiraan Masa -->
        <div class="ref-box">
            <strong>4. Kiraan Masa Trip (Standard Inverse - NI)</strong><br>
            <small>Formula IEC 60255.</small><br>
            <span class="ref-formula">t = TMS × [ 0.14 ÷ (PSM^0.02 - 1) ]</span>
            <br>
            <strong>Contoh:</strong> PSM=10, TMS=0.3.<br>
            a) 10^0.02 = 1.0471<br>
            b) 0.14 ÷ (1.0471 - 1) = 2.97s (Masa Asas)<br>
            c) 2.97s × 0.3 = <strong>0.9s</strong>
        </div>
    </div>
    <div style="margin-top:10px; font-size:0.8rem; text-align:center; color:#666;">
        * Bahagian rujukan ini akan disembunyikan secara automatik apabila anda menekan butang "CETAK".
    </div>
</div>

<script>
    function autoFillDemo() {
        document.getElementById('clientName').value = "Kilang Sawit Maju Sdn Bhd";
        document.getElementById('installLoc').value = "MSB 1";
        document.getElementById('circuitRef').value = "Incomer No. 1";
        document.getElementById('ct_ratio').value = "400/5";
        
        document.getElementById('oc_make').value = "Mikro";
        document.getElementById('oc_model').value = "MK1000";
        document.getElementById('ef_make').value = "Mikro";
        document.getElementById('ef_model').value = "MK1000";

        // Settings from your previous question
        document.getElementById('set_oc_ps').value = 125; // PS %
        document.getElementById('set_oc_tms').value = 0.3;
        
        document.getElementById('set_ef_ps').value = 10; // 10%
        document.getElementById('set_ef_tms').value = 0.1;

        // Injection
        document.getElementById('inj_oc').value = 62.5; // 10x PSM
        document.getElementById('inj_ef').value = 5.0;

        recalcAll();
    }

    function getIECtime(I_inj, I_set, TMS, curve) {
        if(I_inj <= I_set || I_set == 0) return 0;
        let PSM = I_inj / I_set;
        let t = 0;
        
        // IEC Formula: t = TMS * (K / (PSM^a - 1))
        if(curve === "NI") t = TMS * (0.14 / (Math.pow(PSM, 0.02) - 1));
        else if(curve === "VI") t = TMS * (13.5 / (PSM - 1));
        else if(curve === "EI") t = TMS * (80 / (Math.pow(PSM, 2) - 1));
        else if(curve === "DT") t = TMS; // Definite time

        return t > 0 ? t.toFixed(3) : "";
    }

    function recalcAll() {
        // --- 1. OVERCURRENT CALC ---
        let ct_str = document.getElementById('ct_ratio').value; 
        let ct_sec = 5; // Default 5A
        if(ct_str.includes("/1")) ct_sec = 1;

        let oc_ps_val = parseFloat(document.getElementById('set_oc_ps').value) || 0;
        let oc_tms = parseFloat(document.getElementById('set_oc_tms').value) || 0;
        let oc_curve = document.getElementById('oc_curve').value;

        // Convert % to Amps if needed (Assuming input > 20 is %, else A)
        // Standard: PS usually % for IDMT. Let's assume input is %.
        let oc_set_amps = (oc_ps_val / 100) * ct_sec;
        // If user entered raw Amps (e.g. 6.25), use logic:
        if(oc_ps_val < 20 && oc_ps_val > 0) oc_set_amps = oc_ps_val; 

        // Update Test Setting Display
        document.getElementById('test_oc_current').value = oc_set_amps.toFixed(2);
        document.getElementById('test_oc_tms').value = oc_tms;
        document.getElementById('disp_oc_set').value = oc_set_amps.toFixed(2);

        // Calculate TOP for OC
        let oc_inj = parseFloat(document.getElementById('inj_oc').value) || 0;
        document.getElementById('calc_oc_time').value = getIECtime(oc_inj, oc_set_amps, oc_tms, oc_curve);


        // --- 2. EARTH FAULT CALC ---
        let ef_ps_val = parseFloat(document.getElementById('set_ef_ps').value) || 0;
        let ef_tms = parseFloat(document.getElementById('set_ef_tms').value) || 0;
        let ef_curve = document.getElementById('ef_curve').value;

        let ef_set_amps = (ef_ps_val / 100) * ct_sec;
        if(ef_ps_val < 20 && ef_ps_val > 0) ef_set_amps = ef_ps_val; 

        document.getElementById('test_ef_current').value = ef_set_amps.toFixed(2);
        document.getElementById('test_ef_tms').value = ef_tms;
        document.getElementById('disp_ef_set').value = ef_set_amps.toFixed(2);

        // Calculate TOP for EF
        let ef_inj = parseFloat(document.getElementById('inj_ef').value) || 0;
        document.getElementById('calc_ef_time').value = getIECtime(ef_inj, ef_set_amps, ef_tms, ef_curve);
    }
</script>

</body>
</html>
